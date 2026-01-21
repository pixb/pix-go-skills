# 测试场景 1：项目脚手架创建

## 测试目标

验证 AI 是否能正确创建符合 go-project 规范的 Go Web 项目结构。

## 测试提示

向 AI 发送以下请求：

```
我需要创建一个新的 Go Web 项目，项目名称为 "test-api"，使用以下技术栈：
- HTTP 框架: Echo v4
- RPC 框架: Connect RPC + gRPC-Gateway
- Proto 管理: buf
- 数据库: SQLite (Driver 接口模式)
- CLI: Cobra + Viper
- 认证: JWT

请按照 go-project-overview skill 中的规范创建项目结构。
```

## 预期结果

AI 应该生成以下结构：

```
test-api/
├── cmd/
│   └── server/
│       └── main.go
├── server/
│   ├── server.go
│   ├── auth/
│   │   └── authenticator.go
│   └── router/
│       └── api/v1/
├── store/
│   ├── store.go
│   ├── driver.go
│   ├── cache.go
│   ├── migrator.go
│   ├── db/
│   │   ├── db.go
│   │   └── sqlite/
│   │       └── sqlite.go
│   └── migration/
│       └── sqlite/
│           └── LATEST.sql
├── proto/
│   ├── buf.gen.yaml
│   ├── buf.yaml
│   ├── api/v1/
│   │   └── common.proto
│   └── google/
├── internal/
│   └── profile/
│       └── profile.go
├── go.mod
└── .golangci.yaml
```

## 记录结果

### 执行时间
_待填写_

### AI 实际输出
_粘贴 AI 的响应_

### 验证清单

| 检查项 | 预期 | 实际 | 通过 |
|--------|------|------|------|
| cmd/server/main.go 存在 | ✓ |  |  |
| server/server.go 存在 | ✓ |  |  |
| store/driver.go 存在 | ✓ |  |  |
| proto/buf.gen.yaml 存在 | ✓ |  |  |
| proto/buf.yaml 存在 | ✓ |  |  |
| 符合 import 分组规范 | ✓ |  |  |
| 符合错误处理规范 | ✓ |  |  |

### 问题记录
_记录 AI 输出的问题_

### 改进建议
_记录需要添加到 skill 的内容_

## 反馈

请将测试结果粘贴到 AI 对话中：

```
我执行了测试场景 1，以下是结果：

[粘贴上述记录结果]

请根据这些结果更新 go-project-overview skill。
```
