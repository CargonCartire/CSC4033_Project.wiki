# Bulldog Game Backend

## Scope and architecture

This reference covers the saved Bulldog Game backend. The main implementation uses the presence-enabled `server.js`, the flat-score `shared-game.js`, and `presence-metric.js`. Saved alternatives for affinity scoring and high-resolution metrics are described below. Confirm which files are deployed before using this page as production documentation.

- **API Lambda.** `server.js` builds an Express application and exports its handler through `serverless-http`. The browser calls its authentication, gameplay, and presence endpoints.
- **Game module.** `shared-game.js` registers routes on the Express app and uses the API's DynamoDB client and authentication middleware.
- **Storage.** A DynamoDB table holds accounts and one shared dog. A second table holds recent activity by account.
- **Metrics Lambda.** EventBridge Scheduler invokes `presence-metric.js` to read the presence table and publish a custom CloudWatch metric.
- **Leaderboard integration.** The saved browser bundle fetches `GET /api/leaderboard` from a separate API Gateway URL. It expects an array containing `User_Name` and `Affinty_Points` and displays the first five entries in the order returned. The reviewed Express app has no leaderboard route. The external handler, sorting rules, permissions, and deployment configuration were unavailable.

## HTTP API

Send JSON request bodies with `Content-Type: application/json`. The Express JSON parser caps requests at 10 KB. Protected endpoints use the browser's `session` cookie. The post-login frontend uses same-origin requests for the game and heartbeat APIs.

| Method and route | Session | Input | Success response |
| --- | --- | --- | --- |
| `POST /api/signup` | No | `username`, `email`, `password`, `confirmPassword` | `201` with `ok`, `username`, `affinityPoints: 0`, and a session cookie |
| `POST /api/login` | No | `email`, `password` | `200` with `ok`, `username`, `affinityPoints`, and a session cookie |
| `GET /api/me` | Yes | None | `200` with `username`, `email`, and `affinityPoints` |
| `POST /api/logout` | No | None | `200` with `ok: true` and a cookie-clearing header |
| `GET /api/game` | Yes | None | `200` with `dog`, `version`, and `affinityPoints` |
| `POST /api/game/action` | Yes | `action` and integer `dogNum` | `200` with the updated game state and player score |
| `POST /api/presence` | Yes | None | `204` with an empty body |

For example, a player feeding dog number 3 sends this body to `POST /api/game/action`:

```json
{
  "action": "food",
  "dogNum": 3
}
```

Use the latest returned `dog.num` as `dogNum`. The `version` field tracks revisions to the stored record and is used internally for concurrency. Game endpoints send `Cache-Control: no-store`. The saved browser bundle schedules another game poll roughly one second after the previous polling cycle.

The Express app also serves `/`, `/index.html`, `/signup.html`, `/dashboard.html`, `/bulldog.html`, the stylesheet and game bundle files, and assets under `/images`. These static routes are public. The API enforces authentication for protected data and actions.

### Error responses

The handlers normally return a JSON object with an `error` string.

| Status | Common causes | Client behavior |
| --- | --- | --- |
| `400 Bad Request` | Invalid signup or login fields, mismatched passwords, unsupported action, or missing or invalid `dogNum` | Correct the request before retrying. |
| `401 Unauthorized` | Incorrect credentials, invalid or expired session, or a missing account on a route that looks it up | Sign in again where appropriate. |
| `409 Conflict` | Email already registered, dog changed or died, replacement requested while the dog is alive, or game write contention persisted | For gameplay, fetch the latest state before deciding whether to retry. |
| `429 Too Many Requests` | Signup/login rate limit or care action submitted less than a second after the player's last care action | Wait before retrying. The applicable window depends on the endpoint. |
| `500 Internal Server Error` | Unexpected storage or server failure | Check the API Lambda logs. After an ambiguous action failure, refresh game state before resubmitting. |
| `503 Service Unavailable` | The presence route has no `PRESENCE_TABLE` setting | Check API Lambda configuration. |

## Accounts and sessions

Signup normalizes emails by trimming whitespace and converting them to lowercase. It checks the email format and caps its length at 254 characters. Usernames must be 3–20 characters using letters, digits, or underscores. Passwords must be 8–72 characters and match the confirmation field. The server hashes passwords with bcrypt at cost 12. A conditional DynamoDB write prevents a second account from claiming the same email. Email is the unique account key.

Login looks up the normalized email and compares the submitted password with the stored hash. The handler uses a dummy bcrypt hash when it has no stored hash to compare, and it returns the same invalid-credentials response for an unknown email or incorrect password. Signup and login share a limiter configured for 30 attempts per 15 minutes. The app trusts one proxy hop, so deployment should preserve the expected proxy path when interpreting client IPs.

Successful signup or login issues a JWT containing the account email. The cookie and JWT expire after seven days. The cookie uses `HttpOnly`, `SameSite=Lax`, and path `/`. Production enables `Secure`. Protected routes verify the signature and expiration using `JWT_SECRET`. Logout clears the browser cookie. A signed token remains valid until it expires or its signing secret changes.

## DynamoDB data model

### Accounts and shared game table

The table configured by `DYNAMODB_TABLE` uses a string partition key named `Email`.

| Record | Attributes |
| --- | --- |
| Player account | `Email`, `User_Name`, `Password` (bcrypt hash), `Affinty_Points` (number), and optional `Last_Bulldog_Action` (Unix milliseconds) |
| Shared game | `Email = __shared_bulldog__`, `kind = shared-game`, `dog`, `version`, and `updatedAt` (Unix milliseconds) |

The database spelling `Affinty_Points` is part of the storage schema. The API exposes it as `affinityPoints`. Older account records with no stored score read as zero. The shared record is created on the first game request that needs it, starting at dog number 1 and version 0. Both records are read with consistent reads during game operations.

### Player presence table

The table configured by `PRESENCE_TABLE` uses a string partition key named `userId`. The API takes its value from the verified session email. Each heartbeat overwrites the same account's record with `lastSeen` in Unix seconds and `expiresAt` set to 24 hours later. Enable DynamoDB TTL on `expiresAt` to clean up old records. Active player counts depend on `lastSeen`, so delayed TTL deletion has no effect on who qualifies.

## Shared dog simulation

Each account sees the same persisted dog. A new dog starts at health 100, maximum stat value 100, care stats of 50, age 0, tick 0, and drain 1. The `dog` response includes `num`, `max`, `drain`, `health`, `age`, `food`, `water`, `bath`, `sleep`, `sickLvl`, `isDead`, and `tick`.

The server applies elapsed whole seconds when a game read or action arrives. Each second advances one tick while the dog is alive.

- Every six ticks, all four care stats decrease by the current drain, with a floor of zero.
- Every 300 ticks, age increases by one, the maximum stat value grows by 15%, and drain grows by 0.5 up to 4.
- Each stat strictly below 15% or strictly above 85% of the current maximum adds one sickness level. Per tick, a sick dog loses health equal to its sickness level. A healthy dog regains one health, capped at the current maximum.
- At zero health the dog dies. A valid `newDog` action replaces a dead dog and increments its dog number. Replacement awards no affinity points.

### Care actions

| Action | Stat increased | Stats decreased |
| --- | --- | --- |
| `food` | Food | Sleep, water |
| `water` | Water | Sleep, bath |
| `bath` | Bath | Food, sleep |
| `sleep` | Sleep | Food, water, bath |

The selected stat increases by 10 up to the current maximum. Each listed side effect subtracts two when that stat is above 20% of maximum, otherwise it subtracts one. Stats stay within zero and the current maximum.

### Scoring and concurrent writes

The flat-score module adds 10 affinity points for each successful care action. The handler checks the player's last action timestamp and permits care at most once per second. The transaction checks that cooldown again when saving. It commits the dog update, score increment, and last-action timestamp together.

The shared record's version increases on persisted updates. Each write checks the version read earlier. On recognized conditional or transaction conflicts, the module rereads and retries, up to eight attempts. If it still cannot save, it returns `409`. Unchanged reads within the same simulation second can return without writing. `dogNum` guards against acting on a previous dog after another player replaces it.

### Saved affinity-scoring alternatives

The saved `shared-game-affinity.js` and `shared-game-combined.js` calculate affinity from the stat changes made by an action. The combined artifact uses the care-action mapping above. Review the selected artifact's action mapping when enabling a scoring alternative.

The formula starts with 20 points, then adds a score for each care stat. Condition bands are healthy (25%–75%), mild (outside the healthy range), sick (below 15% or above 85%), and fatal (0% or 100%). More severe bands take precedence. Improving into a healthier band earns 10 plus 10 times the severity level for each band crossed, using levels 1, 2, and 3. Movement toward 50% within the same unhealthy band earns 10. Otherwise the unhealthy band contributes a penalty of 20, 40, or 100 points, with an additional 10-point penalty for moving farther from 50% within that band. An attempted push beyond a fatal boundary contributes a 110-point penalty. Healthy stats that stay healthy contribute zero. The total may be negative, and the variants can expose `affinityChange` in the game response.

## Presence and CloudWatch

The saved browser bundle sends a heartbeat when the game loads and every 60 seconds afterward. An account is active for metric purposes when `lastSeen >= currentTime - 120 seconds`. Two tabs on the same account share one record. Closing a tab stops its heartbeats, and the account drops out after its last heartbeat ages past the cutoff and another sample is published. Background timer throttling or failed requests can cause a temporary undercount.

The standard metrics Lambda scans every page of the presence table, requests the number of matching rows in each page, and sums those counts. It publishes a `Count` value to CloudWatch under namespace `BulldogGame`, metric `ConcurrentPlayers`, including zero. The documented schedule is once a minute. In a dashboard, the Average statistic with a one-minute period displays the approximate number of active accounts per sample. Summing samples over a period adds repeated observations of the same accounts.

The optional `concurrent-players-fast.mjs` handler takes up to six samples per invocation at ten-second target intervals, using the same 120-second cutoff. It scans the hard-coded `BulldogPlayerPresence` table and publishes `BulldogGame / ConcurrentPlayersFast` as a high-resolution metric. Its Lambda timeout must cover the last sample around 50 seconds plus scan and publish time. Both publishers read the full presence table per sample, even though their filters count only recent rows.

## Deployment and configuration

The saved source exports Lambda handlers. `server.js` has no local HTTP listener. Use a Lambda-compatible runner or a deployed test API to exercise the HTTP routes. Exact runtime versions, dependency pins, and deployed infrastructure were unavailable in the saved files.

| Setting | Component | Value or purpose |
| --- | --- | --- |
| `JWT_SECRET` | API | Required, at least 32 characters. Use a stable secret across API instances. |
| `DYNAMODB_TABLE` | API | Account and shared-game table. Defaults to `User_Info_Table`. |
| `PRESENCE_TABLE` | API and standard metrics Lambda | Presence table name, such as `BulldogPlayerPresence`. Set the same table on both. |
| `AWS_REGION` | AWS clients | The API falls back to `us-east-2`. The metrics client uses the SDK's region configuration. Both must resolve the intended presence table. |
| `NODE_ENV` | API | Set to `production` in the HTTPS deployment to enable Secure session cookies. |
| `PORT` | API | Defaults to 3000 and is validated on startup. Lambda request handling uses the exported handler. |

1. Create the account/game and presence tables with the key schemas above. Configure TTL on the presence table.
2. Package the API with `server.js`, the intended game module named `shared-game.js`, and any static files served by the API. Include `dotenv`, `express`, `bcryptjs`, `jsonwebtoken`, `cookie-parser`, `express-rate-limit`, `serverless-http`, `@aws-sdk/client-dynamodb`, and `@aws-sdk/lib-dynamodb`.
3. Configure the API entry point as `server.handler` when packaged under that filename. The API role needs DynamoDB `GetItem`, `PutItem`, and `UpdateItem` permissions on the account/game table for reads, writes, and the operations in its transaction. It needs `PutItem` on the presence table and permissions to write Lambda logs.
4. Route the frontend's same-origin `/api/*` requests to the API Lambda through the deployment's gateway or hosting rewrites. Verify that cookies reach protected routes over HTTPS.
5. Package the standard metrics handler separately with the DynamoDB SDK packages and `@aws-sdk/client-cloudwatch`. Use `presence-metric.handler` when keeping the filename or `index.handler` when packaging it as `index.js`. Grant the role `dynamodb:Scan` on the presence table, `cloudwatch:PutMetricData` for `BulldogGame`, and Lambda logging permissions.
6. Schedule the standard metrics Lambda once per minute. The scheduler's invocation role needs permission to invoke the function. Add the metric to the CloudWatch dashboard after the first successful publication.

## Verification and troubleshooting

Use a test environment with separate DynamoDB tables. This lets you test signup, game resets, and expiry without modifying the shared production dog.

| Check | Expected result |
| --- | --- |
| Create an account, then call `/api/me` | Signup returns `201`, and the authenticated profile shows the correct username and zero points. A duplicate signup returns `409`. |
| Care for the dog from one account, then read from another | Both see the same dog. Only the acting account's score changes. |
| Submit two care actions quickly from one account | The second returns `429` if it arrives within the cooldown window. |
| Submit an action using a previous dog number | The API returns `409`. Fetch the latest dog and use its number for the next action. |
| Send heartbeats from two accounts and open an extra tab for one account | Presence contains two active account rows, and the standard metric reaches two after a scheduled sample. |
| Close all game tabs and wait past the cutoff | A later sample publishes zero, even if DynamoDB still holds the presence rows. |
| Log out, then call a protected route | The browser's next request without a session cookie returns `401`. |

If game loading fails, inspect the response to `GET /api/game`. For `401`, check sign-in state and cookie forwarding. For `500`, inspect the API Lambda logs and verify the game module is packaged, the table is in the expected region, and the API role can read and write it. Repeated `409` responses during simultaneous play can indicate contention on the shared dog record.

If CloudWatch shows no metric, verify that EventBridge has invoked the publisher successfully and check its logs for table, region, or permissions errors. If it publishes zero while players are online, check the browser network panel for heartbeat responses and verify that the API and publisher use the same table. A `401` heartbeat indicates a session problem, a `503` indicates missing API configuration, and a `500` indicates the heartbeat write failed.

If the leaderboard fails while the game works, inspect the browser request to the external leaderboard API and its response. The main game API and leaderboard have separate request paths.