# Error Handling

See also: [Security](Security.md) · [Core Components](Core-Components.md) · [Troubleshooting](Troubleshooting.md)

## Socket.IO middleware errors

Both auth middlewares follow the same Socket.IO-idiomatic pattern: call `next()` to allow a connection, or `next(new Error(message))` to reject it.

| Middleware | Rejection message | Condition |
|---|---|---|
| `createPubAuthMiddleware` (`image/index.js:110-127`) | `'Authentication error.'` | wrong secret, no secret (neither `auth.secret` nor `?secret=`), or `EMS_SECRET` unset. The reason is logged as a warning |
| `createSubAuthMiddleware` (`image/index.js:182-203`) | `'Authentication error'` | `jwt.verify` throws (invalid signature, malformed token, wrong algorithm, etc.) |
| `createSubAuthMiddleware` | `'Not authorized'` | valid token, but its `scopes` claim lacks `basic` (or is missing) |
| `createSubAuthMiddleware` | `'No authentication info was provided.'` | `token` query param absent |

When Socket.IO middleware calls `next(err)`, Socket.IO's client-side library surfaces this as a `connect_error` event on the client socket (this is standard Socket.IO middleware behavior, not something implemented in this repository). **This repository does not implement or test any client-side handling of that event** — the demo page (`image/index.html`) does not register a `connect_error` handler, for example.

Every path through both middlewares calls `next` exactly once, so no connection is left unresolved. (Before 2026-11-19, a publisher with no `secret` query parameter was neither accepted nor rejected and the handshake hung.)

## Message-level error handling

Neither `createPubConnectionHandler` (`image/index.js:141-177`) nor `createSubConnectionHandler` (`image/index.js:208-248`) throws or propagates exceptions for malformed event payloads. Missing `execution_id`/`procedure_id` fields are handled by:

1. Logging a `log.warning(...)` call describing what was missing.
2. Returning without emitting/joining anything.

No error is sent back to the client that emitted the malformed message — from the sending client's perspective, a dropped message due to a missing ID is indistinguishable from a message that was never received by the server at all (no ack, no error event).

## Logging as the primary error-visibility mechanism

Every warning/error path in `image/index.js` goes through the winston logger created by `createLogger` (`image/index.js:54-71`), using the custom levels `critical`, `error`, `warning`, `info`, `debug`, `trace`. There is no separate error-tracking/alerting integration (e.g. Sentry) in the repository. Operators are expected to observe failures via stdout logs (the Console transport sends everything to stdout, including `error`/`critical`, per the comment at `image/index.js:65`).

## Process-level error handling

The repository does not register any `process.on('uncaughtException', ...)` or `process.on('unhandledRejection', ...)` handlers. An unhandled synchronous exception or promise rejection in this service would follow Node.js's default behavior (typically crashing the process); this repository provides no supervisory restart logic itself — that responsibility, if any, belongs to the container orchestrator running the image (not documented in this repository).

## Retries

There is no retry logic anywhere in `image/index.js` — not for JWT verification, not for message delivery, not for anything else. Socket.IO's own client-side reconnection behavior (a feature of the `socket.io-client` library, not this repository) is the only retry mechanism that would apply, and it is entirely client-controlled.

## User-facing error surface

The only user-facing (client-visible) errors are the three middleware rejection messages listed above, delivered via Socket.IO's `connect_error` mechanism. The HTTP surface (`GET /`, `GET /api/v2/health`) has no error branches in the handlers themselves — `rootHandler` and `healthHandler` (`image/index.js:76-92`) contain no `try/catch` and always execute their single code path.
