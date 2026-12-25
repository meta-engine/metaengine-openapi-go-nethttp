# metaengine-openapi-go-nethttp

<!-- metaengine:distribution -->
[Package guide](https://www.metaengine.eu/packages/openapi-go-nethttp) · [Go module](https://pkg.go.dev/github.com/meta-engine/metaengine-openapi-go-nethttp) · [Native releases](https://github.com/meta-engine/metaengine-openapi-go-nethttp/releases) · [NuGet engine](https://www.nuget.org/packages/MetaEngine.Go.OpenApi.NetHttp)

## Pinned MetaEngine CLI

For `openapi/go-nethttp` on linux-arm64, linux-x64, osx-arm64, osx-x64, win-x64, install the MetaEngine CLI into your project. Commit the npm lockfile with the generator configuration.

```sh
npm install --save-dev --save-exact @metaengine/cli@0.1.1
```

Use the repository-local `./node_modules/.bin/metaengine` command.
<!-- /metaengine:distribution -->

Generate idiomatic Go `net/http` clients and models from OpenAPI specifications.
**Self-contained — no .NET runtime required.**

Part of [MetaEngine](https://metaengine.eu).

## v1.2.1

The native generator now uses YamlDotNet 18.1.2 for OpenAPI YAML parsing. See [GHSA-r5w3-c3gf-w53h](https://github.com/advisories/GHSA-r5w3-c3gf-w53h).

## Upgrading to v1.2.0

Regenerate your client and change assignments for arrays of 64-bit integers from
`[]int32` to `[]int64`. When a model offers JSON and XML, the client requests JSON.
For structured XML-only operations, generation reports the unsupported media type.
Provide a supported representation such as JSON or exclude those operations before
regenerating. Raw XML strings and binary responses remain supported.

Decoding a union now replaces the previous member on success. Invalid input leaves
the previous value intact, so check the decoding error before using the result.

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
| `--message-pack-requests` | Enable MessagePack for operations that require MessagePack request bodies (requires a MessagePack-capable engine) |
| `--strict-validation` | Fail on OpenAPI spec violations instead of tolerating them |
| `--clean` | Remove stale files from the output directory before writing |
| `--verbose` | Verbose logging |

Generated clients take a `context.Context` and use pointers for optional fields by default.

## Upgrading regenerated Microsoft Graph clients

The Go generator exports six recognized OData annotation fields as `OdataType`, `OdataId`, `OdataContext`, `OdataNextLink`, `OdataCount`, and `OdataDeltaLink`. After regeneration, update callers that reference the earlier `Atodata` fields. The corresponding `@odata.*` JSON keys are preserved. Ordinary `odataId` continues to map to `OdataID`.

## License

MIT
