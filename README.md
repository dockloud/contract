# contract

A centralized repository containing Protocol Buffers API definitions and generated code for the Dockloud microservices.

The repository serves as a single source of truth for service contracts, ensuring consistent communication between services and providing HTTP gateway bindings and OpenAPI documentation.

## API Definitions

The repository contains three service contracts:

| Package | Description |
| --- | --- |
| `auth/v1` | User registration, authentication, and account management. |
| `document/v1` | Document creation, retrieval, updating, and deletion. |
| `link/v1` | Sharing links, access permissions, and document operations through links. |

All API definitions are written using Protocol Buffers (`.proto` files).

HTTP annotations define REST endpoints for use with `grpc-gateway`.

## Generated Code

Generated artifacts are stored in the `gen/` directory.

The repository generates:

- Go message types and serialization code.
- gRPC client and server interfaces.
- HTTP gateway handlers using `grpc-gateway`.
- OpenAPI v2 (Swagger) specifications.

Generated Go packages follow the corresponding API version structure:

```text
gen/
├── auth/
│   └── v1/
├── document/
│   └── v1/
├── link/
│   └── v1/
└── openapi/
```

## Code Generation

The project uses [EasyP](https://easyp.tech/) to manage Protobuf dependencies, code generation, and linting.

To update Protobuf dependencies:

```bash
easyp mod tidy
```

To generate code and validate the contracts:

```bash
easyp generate
easyp lint --path proto
```

The repository also provides Makefile shortcuts:

```bash
make p-generate
make p-tidy
make p-version
```

## OpenAPI Documentation

OpenAPI specifications are generated from the Protobuf definitions.

When a version tag matching `v*` is pushed, GitHub Actions automatically:

1. Generates the Protobuf code and OpenAPI specifications.
2. Lints the API definitions.
3. Packages the generated Swagger files into `swagger.zip`.
4. Publishes the archive as a GitHub Release asset.

## Requirements

- Go 1.27 or later.
- [EasyP](https://easyp.tech/) (currently uses nightly build `v1.0.0-nightly.20261009.1`).
- Protobuf compiler plugins configured through EasyP.
