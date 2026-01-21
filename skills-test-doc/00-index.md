# Skills 测试文档索引

本文档用于测试和验证 go-project 系列 skills 的有效性。通过执行预定义的测试场景，收集 AI 的响应结果，不断优化 skills 内容。

## 测试文档列表

| 文件 | 测试内容 | 状态 |
|------|----------|------|
| [01-project-scaffold.md](./01-project-scaffold.md) | 项目脚手架创建 | 待测试 |
| [02-proto-definition.md](./02-proto-definition.md) | Proto 文件定义 | 待测试 |
| [03-server-implementation.md](./03-server-implementation.md) | Server 层实现 | 待测试 |
| [04-store-layer.md](./04-store-layer.md) | Store 层实现 | 待测试 |
| [05-conventions-check.md](./05-conventions-check.md) | 代码规范检查 | 待测试 |
| [06-integration.md](./06-integration.md) | 端到端集成测试 | 待测试 |

## 测试方法

### 1. 执行测试场景

阅读每个测试文档，按照文档中的提示向 AI 发送请求。

### 2. 记录结果

将 AI 的实际响应与预期结果对比，记录：
- 是否遵循 skills 中的规范
- 遗漏的规范点
- 错误或不准确的代码
- 改进建议

### 3. 反馈优化

根据测试结果更新对应的 skill 文件：
- `go-project-overview` - 项目概述
- `go-project-proto` - Proto 配置
- `go-project-server` - Server 实现
- `go-project-store` - Store 层
- `go-project-conventions` - 代码规范

## 测试原则

1. **渐进式测试**：从简单场景开始，逐步增加复杂度
2. **覆盖所有 skills**：确保每个 skill 都经过测试
3. **真实场景**：使用实际开发中会遇到的需求
4. **记录偏差**：AI 响应与预期的任何差异都应记录

## 开始测试

建议从 [01-project-scaffold.md](./01-project-scaffold.md) 开始。
