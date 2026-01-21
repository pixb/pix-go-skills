---
name: go-project-proto
description: Protocol buffer configuration for Connect RPC + gRPC-Gateway using buf, including plugins, imports, annotations, and code generation
---

# Protocol Buffer Configuration (buf)

## Directory Structure
```
proto/
├── buf.gen.yaml                    # Code generation configuration
├── buf.yaml                        # Lint and breaking change rules
├── buf.lock                        # Dependency lock file (auto-generated)
├── deps.yaml                       # Dependency configuration
├── api/v1/                         # API service definitions
│   ├── auth_service.proto
│   ├── instance_service.proto
│   ├── user_service.proto
│   ├── memo_service.proto          # Example: comprehensive service
│   ├── shortcut_service.proto
│   ├── idp_service.proto
│   ├── activity_service.proto
│   ├── attachment_service.proto
│   └── common.proto                # Shared enums (State, Direction, PageToken)
├── store/                          # Store model definitions
│   ├── user.proto
│   ├── memo.proto
│   ├── resource.proto
│   ├── activity.proto
│   ├── user_setting.proto
│   ├── instance_setting.proto
│   ├── inbox.proto
│   └── idp.proto
├── google/                         # Google API protos (via buf.build/googleapis)
│   └── (downloaded on buf dep get)
└── gen/                            # Generated code (auto-generated)
    ├── api/v1/
    │   ├── *_pb.go                # Protobuf messages
    │   ├── *_connect.go           # Connect RPC handlers
    │   ├── *_grpc.go              # gRPC stubs
    │   └── openapi.yaml           # OpenAPI spec
    └── ...
```

## buf.gen.yaml - Code Generation Configuration

```yaml
version: v2
managed:
  enabled: true
  disable:
    - file_option: go_package
      module: buf.build/googleapis/googleapis
  override:
    - file_option: go_package_prefix
      value: github.com/usememos/memos/proto/gen

plugins:
  # Protocol Buffers Go - generates message types
  - remote: buf.build/protocolbuffers/go
    out: gen
    opt: paths=source_relative

  # gRPC-Go - generates gRPC service stubs (for gRPC-Gateway)
  - remote: buf.build/grpc/go
    out: gen
    opt: paths=source_relative

  # Connect-Go - generates Connect RPC handlers (for browser clients)
  - remote: buf.build/connectrpc/go
    out: gen
    opt: paths=source_relative

  # gRPC-Gateway - generates REST gateways from .proto
  - remote: buf.build/grpc-ecosystem/gateway
    out: gen
    opt: paths=source_relative

  # OpenAPI - generates OpenAPI spec for documentation
  - remote: buf.build/community/google-gnostic-openapi
    out: gen
    opt: enum_type=string

  # TypeScript/ESM - generates TypeScript types for frontend
  - remote: buf.build/bufbuild/es
    out: ../web/src/types/proto
    opt:
      - target=ts
    include_imports: true
```

## buf.yaml - Lint and Breaking Change Rules

```yaml
version: v2
deps:
  - buf.build/googleapis/googleapis

lint:
  use:
    - BASIC
  except:
    - ENUM_VALUE_PREFIX          # Allow enum value prefixes
    - FIELD_NOT_REQUIRED         # Allow optional fields without REQUIRED
    - PACKAGE_DIRECTORY_MATCH    # Allow package != directory
    - PACKAGE_NO_IMPORT_CYCLE    # Allow import cycles
    - PACKAGE_VERSION_SUFFIX     # Allow version suffix
  disallow_comment_ignores: true

breaking:
  use:
    - FILE
  except:
    - EXTENSION_NO_DELETE        # Allow extension deletion
    - FIELD_SAME_DEFAULT         # Allow same default values
```

## Service Definition Pattern

### Required Imports
```protobuf
syntax = "proto3";

package memos.api.v1;

import "api/v1/attachment_service.proto";
import "api/v1/common.proto";
import "google/api/annotations.proto";
import "google/api/client.proto";
import "google/api/field_behavior.proto";
import "google/api/resource.proto";
import "google/protobuf/empty.proto";
import "google/protobuf/field_mask.proto";
import "google/protobuf/timestamp.proto";

option go_package = "gen/api/v1";
```

### Service Definition with HTTP Annotations
```protobuf
service MemoService {
  // CreateMemo creates a memo.
  rpc CreateMemo(CreateMemoRequest) returns (Memo) {
    option (google.api.http) = {
      post: "/api/v1/memos"
      body: "memo"
    };
    option (google.api.method_signature) = "memo";
  }

  // ListMemos lists memos with pagination and filter.
  rpc ListMemos(ListMemosRequest) returns (ListMemosResponse) {
    option (google.api.http) = {get: "/api/v1/memos"};
    option (google.api.method_signature) = "";
  }

  // GetMemo gets a memo.
  rpc GetMemo(GetMemoRequest) returns (Memo) {
    option (google.api.http) = {get: "/api/v1/{name=memos/*}"};
    option (google.api.method_signature) = "name";
  }

  // UpdateMemo updates a memo.
  rpc UpdateMemo(UpdateMemoRequest) returns (Memo) {
    option (google.api.http) = {
      patch: "/api/v1/{memo.name=memos/*}"
      body: "memo"
    };
    option (google.api.method_signature) = "memo,update_mask";
  }

  // DeleteMemo deletes a memo.
  rpc DeleteMemo(DeleteMemoRequest) returns (google.protobuf.Empty) {
    option (google.api.http) = {delete: "/api/v1/{name=memos/*}"};
    option (google.api.method_signature) = "name";
  }
}
```

### Resource Definition Pattern
```protobuf
message Memo {
  option (google.api.resource) = {
    type: "memos.api.v1/Memo"
    pattern: "memos/{memo}"
    name_field: "name"
    singular: "memo"
    plural: "memos"
  };

  // The resource name of the memo.
  // Format: memos/{memo}, memo is the user defined id or uuid.
  string name = 1 [(google.api.field_behavior) = IDENTIFIER];

  // The state of the memo.
  State state = 2 [(google.api.field_behavior) = REQUIRED];

  // The name of the creator.
  // Format: users/{user}
  string creator = 3 [
    (google.api.field_behavior) = OUTPUT_ONLY,
    (google.api.resource_reference) = {type: "memos.api.v1/User"}
  ];

  // Output only. The creation timestamp.
  google.protobuf.Timestamp create_time = 4 [(google.api.field_behavior) = OUTPUT_ONLY];

  // Required. The content of the memo in Markdown format.
  string content = 7 [(google.api.field_behavior) = REQUIRED];
}
```

### Enum Definition
```protobuf
enum Visibility {
  VISIBILITY_UNSPECIFIED = 0;
  PRIVATE = 1;
  PROTECTED = 2;
  PUBLIC = 3;
}
```

### Request/Response Messages
```protobuf
message ListMemosRequest {
  // Optional. The maximum number of memos to return.
  // The service may return fewer than this value.
  int32 page_size = 1 [(google.api.field_behavior) = OPTIONAL];

  // Optional. A page token, received from a previous `ListMemos` call.
  string page_token = 2 [(google.api.field_behavior) = OPTIONAL];

  // Optional. The order to sort results by.
  // Default to "display_time desc".
  string order_by = 4 [(google.api.field_behavior) = OPTIONAL];

  // Optional. Filter to apply to the list results (CEL expression).
  string filter = 5 [(google.api.field_behavior) = OPTIONAL];
}

message ListMemosResponse {
  // The list of memos.
  repeated Memo memos = 1;

  // A token that can be sent as `page_token` to retrieve the next page.
  string next_page_token = 2;
}
```

## Common.proto - Shared Types
```protobuf
syntax = "proto3";
package memos.api.v1;
option go_package = "gen/api/v1";

enum State {
  STATE_UNSPECIFIED = 0;
  NORMAL = 1;
  ARCHIVED = 2;
}

// Used internally for obfuscating the page token.
message PageToken {
  int32 limit = 1;
  int32 offset = 2;
}

enum Direction {
  DIRECTION_UNSPECIFIED = 0;
  ASC = 1;
  DESC = 2;
}
```

## Field Behavior Annotations

| Annotation | Usage |
|------------|-------|
| `(google.api.field_behavior) = REQUIRED` | Field is required |
| `(google.api.field_behavior) = OPTIONAL` | Field is optional |
| `(google.api.field_behavior) = OUTPUT_ONLY` | Field is server-generated |
| `(google.api.field_behavior) = IDENTIFIER` | Field is the resource identifier |

## Resource Reference Pattern
```protobuf
// Reference to another resource
string creator = 3 [
  (google.api.field_behavior) = OUTPUT_ONLY,
  (google.api.resource_reference) = {type: "memos.api.v1/User"}
];

// Optional reference
optional string parent = 16 [
  (google.api.field_behavior) = OUTPUT_ONLY,
  (google.api.resource_reference) = {type: "memos.api.v1/Memo"}
];
```

## Commands

```bash
# Install dependencies (downloads googleapis)
cd proto && buf dep update

# Generate code from proto files
cd proto && buf generate

# Lint proto files
cd proto && buf lint

# Check for breaking changes
cd proto && buf breaking --against .git#main

# Check breaking changes against a specific ref
cd proto && buf breaking --against .git#v1.0.0
```

## Generated Output

After running `buf generate`:

```
gen/                                   # Output directory (specified by out: gen)
└── api/v1/
    ├── auth_service.pb.go            # Message types (paths=source_relative keeps dir structure)
    ├── auth_service.connect.go       # Connect handlers
    ├── auth_service_grpc.go          # gRPC stubs
    ├── memo_service.pb.go
    ├── memo_service.connect.go
    ├── memo_service_grpc.go
    └── openapi.yaml                  # OpenAPI spec
```

**关键配置说明：**

- `out: gen` - 输出到 `proto/gen` 目录
- `opt: paths=source_relative` - 保持源文件目录结构
- `option go_package = "gen/api/v1"` - 指定 Go 包路径（import 路径）

**生成的代码 import 路径：**
```go
import v1pb "github.com/usememos/memos/gen/api/v1"
```

## Best Practices

1. **One service per file**: `*_service.proto` for each service
2. **Shared types**: Use `common.proto` for enums used across services
3. **Resource patterns**: Use `google.api.resource` for REST resources
4. **Field behavior**: Always annotate REQUIRED/OUTPUT_ONLY/OPTIONAL
5. **Method signature**: Document parameters with `google.api.method_signature`
6. **Comments**: Document all RPC methods and message fields
7. **Versioning**: Use semantic versioning in `buf.lock`
