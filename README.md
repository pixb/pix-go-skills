# Pix Go Skills

AI Agent 开发规范技能库，基于 memos 项目架构，用于 Go Web 项目开发。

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

## 技能列表

| Skill | 描述 | 专注领域 | 行数 |
|-------|------|---------|------|
| `go-project-overview` | 项目结构、技术栈、命令 | 项目入口、技术选型 | 143 |
| `go-project-main` | CLI、Cobra/Viper、Profile | 入口、配置、Signal | 212 |
| `go-project-server` | Echo、cmux、双协议、Interceptors | 服务器、路由、拦截器 | 317 |
| `go-project-proto` | buf 配置、proto 定义模式 | API 定义、代码生成 | 268 |
| `go-project-store` | Driver 接口、Store 包装器、迁移 | 数据层、缓存、Schema | 356 |
| `go-project-conventions` | 错误处理、import 规范、lint | 代码风格 | 101 |

**总计**: 1397 行

## 技能职责

```
┌─────────────────────────────────────────────────────────┐
│                    go-project-overview                   │
│         项目结构 | 技术栈 | 命令 | 工作流 | Skill Map    │
└─────────────────────────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ go-project- │   │ go-project- │   │  go-project │
│    main     │   │   server    │   │   -proto    │
│ CLI/配置    │   │ Echo/cmux   │   │   buf/proto │
└─────────────┘   └─────────────┘   └─────────────┘
                          │
                          ▼
                ┌─────────────────┐
                │ go-project-store│
                │ Driver/迁移/缓存│
                └─────────────────┘
                          │
                          ▼
                ┌─────────────────┐
                │go-project-      │
                │conventions      │
                │ 代码规范        │
                └─────────────────┘
```

## 使用方法

### OpenCode

**全局安装（推荐）**

```bash
mkdir -p ~/.config/opencode/skills
cp -r .opencode/skills/* ~/.config/opencode/skills/
```

**项目安装**

```bash
mkdir -p .opencode/skills
cp -r .opencode/skills/* .opencode/skills/
```

### 向 AI 提问

```
创建新项目
> 帮我创建一个 Go Web 项目，参考 go-project-overview 的结构

实现服务器
> 使用 go-project-server 的模式添加 cmux 端口复用

添加 API
> 参考 go-project-proto 为用户模块添加 proto 定义

数据模型
> 参考 go-project-store 创建一个 Memo 模型和迁移文件

代码检查
> 检查代码是否符合 go-project-conventions 规范
```

## 目录结构

```
pix-go-skills/
├── README.md
├── go-project.yaml              # YAML 格式参考
├── skills-test-doc/             # 通用测试场景
├── .opencode/
│   └── skills/
│       ├── go-project-overview/      # 项目入口
│       ├── go-project-main/          # CLI/配置
│       ├── go-project-server/        # 服务器
│       ├── go-project-proto/         # Proto
│       ├── go-project-store/         # 数据层
│       └── go-project-conventions/   # 规范
```

## 工作流参考

### 添加 API 端点

```
1. proto/api/v1/*_service.proto  (go-project-proto)
2. buf generate                   (go-project-overview)
3. server/router/api/v1/*_service.go  (go-project-server)
4. Register in v1.go             (go-project-server)
5. Add to acl_config.go          (go-project-server)
```

### 添加数据库模型

```
1. store/migration/{driver}/NN__desc.sql  (go-project-store)
2. Update LATEST.sql                       (go-project-store)
3. Update store/driver.go interface        (go-project-store)
4. Implement in store/db/{driver}/*.go    (go-project-store)
```

### 添加后台任务

```
1. server/runner/*.go   (go-project-server)
2. Register in StartBackgroundRunners  (go-project-server)
```

## 其他 IDE

- **Cursor**: 放入 `.cursor/rules/`
- **Claude**: 放入 `~/.claude/skills/`
- **Copilot**: 放入 `.github/copilot-instructions.md`

## License

MIT
