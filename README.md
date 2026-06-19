# metaengine-openapi-go-nethttp

Generate idiomatic Go `net/http` clients and models from OpenAPI specifications.
**Self-contained — no .NET runtime required.**

Part of [MetaEngine](https://metaengine.eu).

## Install

**go install**

```sh
go install github.com/meta-engine/metaengine-openapi-go-nethttp@latest
```

**Homebrew**

```sh
brew install meta-engine/tap/metaengine-openapi-go-nethttp
```

**Shell (macOS / Linux)**

```sh
curl -fsSL https://raw.githubusercontent.com/meta-engine/metaengine-openapi-go-nethttp/main/install.sh | sh
```

Or download a prebuilt binary for your platform from the [Releases page](https://github.com/meta-engine/metaengine-openapi-go-nethttp/releases).

## Usage

```sh
metaengine-openapi-go-nethttp <input> <output> <module> <package> [flags]
```

| Argument | Description |
| --- | --- |
| `input` | OpenAPI spec file path or URL |
| `output` | Output directory for the generated code |
| `module` | Go module name (e.g. `github.com/acme/api`) |
| `package` | Go package name (e.g. `client`) |

### Example

```sh
metaengine-openapi-go-nethttp api.yaml ./client github.com/acme/api client \
  --documentation --error-handling --retries 3
```

### Flags

| Flag | Description |
| --- | --- |
| `--documentation` | Generate Go doc comments |
| `--options-threshold <n>` | Use an options struct for methods with more than `n` parameters |
| `--validate-struct-tags` | Add `validate` struct tags to generated models |
| `--timeout <seconds>` | Set the HTTP client timeout |
| `--base-url-env <name>` | Read the base URL from this environment variable at runtime |
| `--bearer-auth <env>` | Add bearer-token auth; the token is read from this environment variable |
| `--bearer-header <name>` | Use a custom header name for the bearer token (with `--bearer-auth`) |
| `--basic-auth <userEnv:passEnv>` | Add basic auth; username/password read from these environment variables |
| `--retries [n]` | Retry failed requests, optionally capping at `n` attempts |
| `--header <name:env>` | Add a custom request header sourced from an environment variable (repeatable) |
| `--middleware` | Generate a request/response middleware hook on the client |
| `--error-handling` | Map HTTP error status codes to Go errors (`>= 400` → typed `*HTTPStatusError`) |
| `--throw-for <codes>` | Return a formatted error (`HTTP <code>: <body>`) for these status codes (comma-separated) |
| `--return-null-for <codes>` | Return the `ErrNullResponse` sentinel for these status codes |
| `--return-error-for <codes>` | Return a typed `*HTTPStatusError` for these status codes |
| `--include-tags <tags>` | Only generate operations carrying these tags (comma-separated) |
| `--strict-validation` | Fail on OpenAPI spec violations instead of tolerating them |
| `--clean` | Remove stale files from the output directory before writing |
| `--verbose` | Verbose logging |

Generated clients take a `context.Context` and use pointers for optional fields by default.

## License

MIT
