# Pix Go Skills

AI Agent 开发规范技能库，用于 Go 项目开发时快速选择技术方案。

## 使用方法

### OpenCode

**全局安装（所有项目可用）**

```bash
# Windows
mkdir -p %APPDATA%\opencode\skills
cp -r .opencode/skills/* %APPDATA%\opencode\skills\

# Linux/macOS
mkdir -p ~/.config/opencode/skills
cp -r .opencode/skills/* ~/.config/opencode/skills/
```

**项目安装（仅当前项目可用）**

```bash
mkdir -p .opencode/skills
cp -r .opencode/skills/* .opencode/skills/
```

**对话中使用**

```bash
/skill: go-project-overview   # 项目概述
/skill: go-project-main       # 主入口、CLI、配置
/skill: go-project-proto      # Proto 配置
/skill: go-project-server     # Server 实现
/skill: go-project-store      # Store 层
/skill: go-project-conventions # 代码规范
```

AI 会自动发现并加载相关 skill。

### 向 AI 提问示例

```
创建新项目
> 帮我创建一个 Go Web 项目，使用 Echo 框架和 PostgreSQL

添加 API
> 为用户模块添加 Create/Get/List/Delete 接口，使用 buf 管理 proto

添加模型
> 创建一个 Memo 模型，包含 content、creator_id 字段，并添加迁移文件

实现认证
> 为项目添加 JWT 认证中间件，支持 access token 和 refresh token

代码规范
> 检查我的代码是否符合 go-project-conventions 规范
```

### 其他 IDE

- **Cursor**: 放入 `.cursor/rules/`
- **Claude**: 放入 `~/.claude/skills/`
- **Copilot**: 放入 `.github/copilot-instructions.md`

## 目录结构

```
pix-go-skills/
├── README.md
├── go-project.yaml              # 备用 YAML 格式
├── skills-test-doc/             # 测试文档
├── memos-skills-test-doc/       # memos 专用测试
└── .opencode/
    └── skills/
        ├── go-project-overview/      # 项目概述
        ├── go-project-main/          # 主入口、CLI、配置
        ├── go-project-proto/         # Proto 配置
        ├── go-project-server/        # Server 实现
        ├── go-project-store/         # Store 层
        └── go-project-conventions/   # 代码规范
```

## 技能列表

| Skill | 描述 | 行数 |
|-------|------|------|
| `go-project-overview` | 项目结构、技术栈概述 | 70 |
| `go-project-main` | CLI、配置、服务器启动 | 120 |
| `go-project-proto` | buf 配置、proto 规范 | 80 |
| `go-project-server` | Echo + Connect RPC + 拦截器 | 150 |
| `go-project-store` | Driver 接口、缓存、迁移 | 220 |
| `go-project-conventions` | 错误处理、import、lint | 80 |

## 技术栈

| 技术 | 方案 |
|------|------|
| HTTP | Echo v4 |
| RPC | Connect RPC + gRPC-Gateway |
| Proto | buf |
| 数据库 | SQLite/MySQL/PostgreSQL (Driver 接口) |
| CLI | Cobra + Viper |
| 认证 | JWT + PAT |
| Lint | golangci-lint |

## 添加新技能

1. 创建 `.opencode/skills/<name>/SKILL.md`
2. Frontmatter 包含 `name` 和 `description`
3. 建议控制在 200 行以内

## 测试验证

```bash
# 通用 Go 项目测试
cd skills-test-doc && ./run-tests.sh

# memos 专用场景测试
cd memos-skills-test-doc && ./run-tests.sh
```

## License

MIT
