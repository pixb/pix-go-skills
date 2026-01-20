# Pix Go Skills

AI Agent 开发规范技能库，用于 Go 项目开发时快速选择技术方案。

## 使用方法

### OpenCode

**方式一：全局安装（所有项目可用）**

```bash
# Windows - 使用 %APPDATA% 环境变量
mkdir -p %APPDATA%\opencode\skills\go-project
cp .opencode/skills/go-project/SKILL.md %APPDATA%\opencode\skills\go-project\

# Linux/macOS - 使用 ~ 或 $HOME
mkdir -p ~/.config/opencode/skills/go-project
cp .opencode/skills/go-project/SKILL.md ~/.config/opencode/skills/go-project/
```

**方式二：项目安装（仅当前项目可用）**

```bash
# 在项目根目录执行
mkdir -p .opencode/skills
cp -r ~/.config/pix-go-skills/.opencode/skills/go-project .opencode/skills/
# 或使用绝对路径
cp -r /path/to/pix-go-skills/.opencode/skills/go-project .opencode/skills/
```

**对话中使用**

在 OpenCode 对话中直接调用：

```
/skill: go-project
```

或让 AI 自动发现并加载：

```
我需要创建一个 RESTful API 项目，使用 Echo 框架和 SQLite
```

AI 会自动识别需求并加载 `go-project` skill，遵循：
- Echo v4 框架 + middleware
- SQLite driver (`modernc.org/sqlite`)
- 错误处理 (`pkg/errors.Wrap`)
- 项目结构规范

### 向 AI 提问示例

安装 skill 后，可通过以下方式向 AI 提问：

**创建新项目**
```
帮我创建一个 Go Web 项目，使用 Echo 框架和 PostgreSQL 数据库
```

**添加 API 接口**
```
为用户模块添加 Create/Get/List/Delete 接口，使用 buf 管理 proto 文件
```

**添加数据库模型**
```
创建一个 Memo 模型，包含 content、creator_id、created_at 字段，并添加迁移文件
```

**实现认证**
```
为项目添加 JWT 认证中间件，支持 access token 和 refresh token
```

**编写测试**
```
为 UserStore 编写单元测试，使用 test.NewTestingStore 模式
```

**代码审查**
```
检查我的代码是否符合 go-project 规范，特别关注错误处理和导入分组
```

**设置 lint**
```
帮我配置 golangci-lint 和 goimports
```

### Cursor

放入项目 `.cursor/rules/` 目录：

```bash
cp .opencode/skills/go-project/SKILL.md /path/to/project/.cursor/rules/
```

或放入全局规则目录（参考 Cursor 文档）。

### Claude / Claude Desktop

支持 Claude 兼容格式：

```bash
mkdir -p ~/.claude/skills/go-project
cp .opencode/skills/go-project/SKILL.md ~/.claude/skills/go-project/
```

### GitHub Codespaces / Copilot

在项目创建 `.github/copilot-instructions.md`，引用 skill 内容：

```markdown
# Go Project Guidelines

<!-- 引用 .opencode/skills/go-project/SKILL.md 内容 -->
```

### 其他 AI IDE

大多数 AI IDE 支持 Markdown 格式的规则文件，将 `SKILL.md` 放入对应规则目录即可。

## 目录结构

```
pix-go-skills/
├── README.md
├── go-project.yaml              # 备用：通用 YAML 格式
└── .opencode/
    └── skills/
        └── go-project/
            └── SKILL.md         # OpenCode 专用 Markdown 格式

# 全局安装后的目录结构
~/.config/opencode/skills/go-project/
└── SKILL.md
```

## 技能列表

### go-project

适用于标准 Go Web 项目开发，包含：

| 技术 | 方案 |
|------|------|
| HTTP 框架 | Echo v4 |
| RPC 框架 | Connect RPC + gRPC-Gateway |
| Proto 管理 | buf |
| 数据库 | SQLite/MySQL/PostgreSQL (Driver 接口模式) |
| CLI | Cobra + Viper |
| 认证 | JWT + PAT |
| 错误处理 | pkg/errors, gRPC status |
| Lint | golangci-lint |
| 代码风格 | goimports 导入分组 |

## 项目结构规范

```
project/
├── cmd/              # 入口点
├── server/           # HTTP/gRPC 服务
│   ├── auth/         # 认证逻辑
│   ├── router/       # 路由
│   └── runner/       # 后台任务
├── store/            # 数据层
│   ├── db/{driver}/  # 数据库实现
│   ├── migration/    # 迁移文件
│   └── test/         # 测试工具
├── proto/            # Protocol Buffers
├── plugin/           # 插件系统
└── internal/         # 内部工具
```

## 常用命令

```bash
# 启动开发服务器
go run ./cmd/server --mode dev --port 8080

# 运行测试
go test ./...

# 单个测试
go test -run TestName ./path/...

# 代码检查
golangci-lint run

# 格式化导入
goimports -w .
```

## 添加新技能

1. 创建 `.opencode/skills/<name>/SKILL.md`
2. Frontmatter 包含 `name` 和 `description`
3. 目录名与 `name` 一致（只允许小写字母、数字、连字符）
4. 提交到本仓库

示例 frontmatter：

```yaml
---
name: go-api-rest
description: RESTful API development guidelines for Go
---
```

## 文件说明

| 文件 | 用途 |
|------|------|
| `SKILL.md` | OpenCode 专用格式（Markdown + YAML frontmatter） |
| `go-project.yaml` | 通用格式，适用于其他工具或作为备份 |

## License

MIT
