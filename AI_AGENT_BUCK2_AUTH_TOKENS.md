# AI Agent Instructions: Buck2 Auth Tokens

How auth tokens are handled when a Buck2 build runs. Use this when setting up remote execution or debugging an authentication failure.

A build can involve two separate tokens:

| Token | Who creates it | What it protects |
|---|---|---|
| Remote execution token | You, through your remote execution provider | The remote cache and execution service |
| Daemon token | Buck2, each time its daemon starts | The local Buck2 daemon |

`RE_TOKEN` and the `authorization` header below are examples. The provider decides the header name; BuildBuddy, for instance, uses `x-buildbuddy-api-key`.

## Remote execution token

```mermaid
sequenceDiagram
    autonumber
    participant S as Shell or CI
    participant C as buck2 command
    participant D as buck2 daemon
    participant R as Remote backend
    participant W as Worker

    Note over S: RE_TOKEN is set in the environment
    Note over S,C: .buckconfig only names the variable:<br/>http_headers = authorization:Bearer $RE_TOKEN
    S->>C: buck2 build (command inherits RE_TOKEN)
    opt No suitable daemon is running
        C->>D: Start daemon (daemon inherits RE_TOKEN)
    end
    C->>D: Build request (does not contain RE_TOKEN)
    Note over D: On first remote use, replace $RE_TOKEN<br/>with the value in the daemon's environment
    D->>R: Ask for capabilities, with auth header
    alt Token accepted
        R-->>D: Capabilities
        loop Each remote action
            D->>R: Cache lookup, uploads and execute, with auth header
            R->>W: Run action (Buck2 adds no token)
            W-->>R: Outputs
            R-->>D: Result
            D->>R: Download outputs, with auth header
        end
        D-->>C: Build result
    else Token rejected
        R-->>D: UNAUTHENTICATED (Buck2 does not retry the call)
        D-->>C: Error
    end
```

Requests use TLS unless `tls = false` is set. How the backend passes work to its workers depends on the provider.

## Daemon token

This happens on every build, with or without remote execution. It needs no configuration, and the token is not sent to the remote backend.

```mermaid
sequenceDiagram
    autonumber
    participant C as buck2 command
    participant F as buckd.info file
    participant D as buck2 daemon

    Note over D: At startup, generate 20 random letters
    D->>F: Write port and token
    C->>F: Read port and token
    F-->>C: Port and token
    C->>D: Build request to 127.0.0.1<br/>with x-buck-auth-token header
    Note over D: Compare with its own copy
    alt Token matches
        D-->>C: Run the build
    else Token is missing or wrong
        D-->>C: UNAUTHENTICATED
    end
```

## Rules for the agent

- **After changing the remote token, run `buck2 kill`, then build again.** A running daemon keeps the environment it started with. Changing the variable does not restart it.
- **Never write a token value into `.buckconfig`.** Reference an environment variable instead.
- **Do not paste header errors into tickets or pull requests without checking them.** If the token is not a valid header value, for example because it contains a line break, Buck2's error includes the full value.
- **Treat the token as visible to local actions.** Run actions executed on the local machine inherit most of the daemon's environment.
- **Never print or commit `buckd.info`.** It contains the daemon token.

A client certificate can be used instead of a remote token if the provider supports it. Set `tls_client_cert` to the path of a PEM file that holds the certificate and its private key.

## Sources

Based on open-source Buck2 at commit [`641008d`](https://github.com/facebook/buck2/tree/641008d49d2384d5a31bcef8f7260e3177ea4641) (21 December 2026), read from source and not tested against a live build:

- [Remote execution docs](https://github.com/facebook/buck2/blob/641008d49d2384d5a31bcef8f7260e3177ea4641/docs/users/remote_execution.md)
- [Remote execution client](https://github.com/facebook/buck2/blob/641008d49d2384d5a31bcef8f7260e3177ea4641/remote_execution/oss/re_grpc/src/client.rs)
- [Daemon startup](https://github.com/facebook/buck2/blob/641008d49d2384d5a31bcef8f7260e3177ea4641/app/buck2_daemon/src/daemon.rs) and [daemon token check](https://github.com/facebook/buck2/blob/641008d49d2384d5a31bcef8f7260e3177ea4641/app/buck2_server/src/daemon/server.rs)
