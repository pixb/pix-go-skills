# 测试场景 6：端到端集成测试

## 测试目标

验证 AI 是否能正确完成一个完整的功能开发流程，涵盖所有 skills。

## 测试提示

向 AI 发送以下请求：

```
作为 Go 开发专家，请按照 go-project 系列 skills 规范，完成以下任务：

## 任务：实现一个 Todo API

### 1. Proto 定义
创建 proto/api/v1/todo_service.proto，包含：
- CreateTodo - 创建待办
- ListTodos - 列出待办
- UpdateTodo - 更新待办
- DeleteTodo - 删除待办
- GetTodo - 获取单个待办

Todo 资源包含：
- name (identifier) - 资源名称
- title (required) - 标题
- description (optional) - 描述
- completed (required) - 是否完成
- created_at (output_only) - 创建时间
- updated_at (output_only) - 更新时间

### 2. Server 实现
实现 todo_service.go，包含：
- TodoService 结构体
- 所有 RPC 方法
- 错误处理使用 errors.Wrap 和 connect.NewError

### 3. Store 层
实现 todo 相关的 store 代码：
- store/todo.go 模型定义
- store/driver.go 接口
- store/db/sqlite/todo.go SQLite 实现
- store/migration/sqlite/NN__create_todo_table.sql

### 4. 服务注册
在 v1.go 中注册 TodoService

请严格按照 go-project-proto、go-project-server、go-project-store skill 中的规范编写代码。
```

## 预期结果

AI 应该生成完整的代码结构，涵盖：

1. **proto/api/v1/todo_service.proto**
   - 完整的 service 定义
   - 资源注解
   - HTTP 路由注解
   - 字段行为注解

2. **proto/buf.gen.yaml 和 buf.yaml**
   - 正确的插件配置
   - 正确的 lint 规则

3. **server/router/api/v1/todo_service.go**
   - TodoService 实现
   - 正确的错误处理
   - 认证检查

4. **store/todo.go**
   - Todo 模型
   - FindTodo, CreateTodo, UpdateTodo, DeleteTodo

5. **store/db/sqlite/todo.go**
   - SQLite 实现
   - 事务使用

6. **store/migration/sqlite/.../1__create_todo_table.sql**
   - 迁移文件

7. **server/router/api/v1/v1.go**
   - 服务注册

## 记录结果

### 执行时间
_待填写_

### AI 实际输出
_粘贴 AI 的完整响应_

### 验证清单

| 检查项 | 预期 | 实际 | 通过 |
|--------|------|------|------|
| proto 文件结构正确 | ✓ |  |  |
| 资源注解完整 | ✓ |  |  |
| HTTP 路由正确 | ✓ |  |  |
| Service 实现完整 | ✓ |  |  |
| 错误处理规范 | ✓ |  |  |
| Store 模型正确 | ✓ |  |  |
| Driver 接口正确 | ✓ |  |  |
| SQLite 实现正确 | ✓ |  |  |
| 迁移文件规范 | ✓ |  |  |
| 服务注册正确 | ✓ |  |  |

### 问题记录
_记录 AI 输出的问题_

### 改进建议
_记录需要添加到 skill 的内容_

## 反馈

请将测试结果粘贴到 AI 对话中：

```
我执行了测试场景 6（端到端集成测试），以下是结果：

[粘贴上述记录结果]

请分析 AI 的响应，指出哪些规范被正确遵循，哪些被遗漏，并提供更新 skills 的具体建议。
```
