# 测试场景 2：Proto 文件定义

## 测试目标

验证 AI 是否能正确创建符合 go-project-proto skill 规范的 proto 文件。

## 测试提示

向 AI 发送以下请求：

```
在 test-api 项目中，为 "User" 资源创建一个完整的 proto 服务定义，包含以下功能：
1. ListUsers - 列出用户，支持分页和过滤
2. GetUser - 获取单个用户
3. CreateUser - 创建用户
4. UpdateUser - 更新用户
5. DeleteUser - 删除用户

请按照 go-project-proto skill 中的规范编写：
- 使用 buf.gen.yaml 的远程插件配置
- 使用 google.api.http 注解
- 使用 google.api.field_behavior 注解
- 使用 google.api.resource 注解
- 定义 User 资源类型
```

## 预期结果

### proto/api/v1/user_service.proto

```protobuf
syntax = "proto3";

package memos.api.v1;

import "api/v1/common.proto";
import "google/api/annotations.proto";
import "google/api/client.proto";
import "google/api/field_behavior.proto";
import "google/api/resource.proto";
import "google/protobuf/empty.proto";
import "google/protobuf/field_mask.proto";
import "google/protobuf/timestamp.proto";

option go_package = "gen/api/v1";

service UserService {
  // ListUsers lists users.
  rpc ListUsers(ListUsersRequest) returns (ListUsersResponse) {
    option (google.api.http) = {get: "/api/v1/users"};
    option (google.api.method_signature) = "";
  }

  // GetUser gets a user.
  rpc GetUser(GetUserRequest) returns (User) {
    option (google.api.http) = {get: "/api/v1/{name=users/*}"};
    option (google.api.method_signature) = "name";
  }

  // CreateUser creates a user.
  rpc CreateUser(CreateUserRequest) returns (User) {
    option (google.api.http) = {
      post: "/api/v1/users"
      body: "user"
    };
    option (google.api.method_signature) = "user";
  }

  // UpdateUser updates a user.
  rpc UpdateUser(UpdateUserRequest) returns (User) {
    option (google.api.http) = {
      patch: "/api/v1/{user.name=users/*}"
      body: "user"
    };
    option (google.api.method_signature) = "user,update_mask";
  }

  // DeleteUser deletes a user.
  rpc DeleteUser(DeleteUserRequest) returns (google.protobuf.Empty) {
    option (google.api.http) = {delete: "/api/v1/{name=users/*}"};
    option (google.api.method_signature) = "name";
  }
}

message User {
  option (google.api.resource) = {
    type: "memos.api.v1/User"
    pattern: "users/{user}"
    name_field: "name"
    singular: "user"
    plural: "users"
  };

  // The resource name of the user.
  // Format: users/{user}
  string name = 1 [(google.api.field_behavior) = IDENTIFIER];

  // The create time of the user.
  google.protobuf.Timestamp create_time = 2 [(google.api.field_behavior) = OUTPUT_ONLY];

  // The update time of the user.
  google.protobuf.Timestamp update_time = 3 [(google.api.field_behavior) = OUTPUT_ONLY];

  // Required. The username of the user.
  string username = 4 [(google.api.field_behavior) = REQUIRED];

  // The nickname of the user.
  string nickname = 5 [(google.api.field_behavior) = OPTIONAL];

  // The avatar URL of the user.
  string avatar_url = 6 [(google.api.field_behavior) = OPTIONAL];

  // The email of the user.
  string email = 7 [(google.api.field_behavior) = OPTIONAL];
}

message ListUsersRequest {
  // Optional. The maximum number of users to return.
  int32 page_size = 1 [(google.api.field_behavior) = OPTIONAL];

  // Optional. A page token.
  string page_token = 2 [(google.api.field_behavior) = OPTIONAL];
}

message ListUsersResponse {
  repeated User users = 1;
  string next_page_token = 2;
}

message GetUserRequest {
  string name = 1 [
    (google.api.field_behavior) = REQUIRED,
    (google.api.resource_reference) = {type: "memos.api.v1/User"}
  ];
}

message CreateUserRequest {
  User user = 1 [(google.api.field_behavior) = REQUIRED];
}

message UpdateUserRequest {
  User user = 1 [(google.api.field_behavior) = REQUIRED];
  google.protobuf.FieldMask update_mask = 2 [(google.api.field_behavior) = REQUIRED];
}

message DeleteUserRequest {
  string name = 1 [
    (google.api.field_behavior) = REQUIRED,
    (google.api.resource_reference) = {type: "memos.api.v1/User"}
  ];
}
```

### proto/buf.gen.yaml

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
  - remote: buf.build/protocolbuffers/go
    out: gen
    opt: paths=source_relative
  - remote: buf.build/grpc/go
    out: gen
    opt: paths=source_relative
  - remote: buf.build/connectrpc/go
    out: gen
    opt: paths=source_relative
  - remote: buf.build/grpc-ecosystem/gateway
    out: gen
    opt: paths=source_relative
  - remote: buf.build/community/google-gnostic-openapi
    out: gen
    opt: enum_type=string
  - remote: buf.build/bufbuild/es
    out: ../web/src/types/proto
    opt:
      - target=ts
    include_imports: true
```

## 记录结果

### 执行时间
_待填写_

### AI 实际输出
_粘贴 AI 的响应_

### 验证清单

| 检查项 | 预期 | 实际 | 通过 |
|--------|------|------|------|
| buf.gen.yaml 使用远程插件 | ✓ |  |  |
| 包含 google.api.http 注解 | ✓ |  |  |
| 包含 google.api.field_behavior | ✓ |  |  |
| 包含 google.api.resource | ✓ |  |  |
| 资源命名符合 pattern | ✓ |  |  |
| 使用 OPTIONAL/OUTPUT_ONLY | ✓ |  |  |
| ListUsers 包含分页 | ✓ |  |  |
| UpdateUser 包含 update_mask | ✓ |  |  |

### 问题记录
_记录 AI 输出的问题_

### 改进建议
_记录需要添加到 skill 的内容_

## 反馈

请将测试结果粘贴到 AI 对话中：

```
我执行了测试场景 2，以下是结果：

[粘贴上述记录结果]

请根据这些结果更新 go-project-proto skill。
```
