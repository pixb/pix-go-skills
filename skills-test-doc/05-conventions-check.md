# 测试场景 5：代码规范检查

## 测试目标

验证 AI 是否能正确应用 go-project-conventions skill 中的规范。

## 测试提示

向 AI 发送以下请求：

```
请检查以下 Go 代码是否符合 go-project-conventions skill 中的规范：

```go
package main

import "fmt"
import "os"
import "github.com/labstack/echo/v4"
import "github.com/pkg/errors"
import "github.com/usememos/memos/store"

func main() {
    e := echo.New()
    e.GET("/", func(c echo.Context) error {
        return fmt.Errorf("error occurred")
    })
    e.Start(":8080")
}

func getUser(id int) (*store.User, error) {
    user, err := store.GetUser(id)
    if err != nil {
        return nil, err
    }
    return user, nil
}
```

如果不符合规范，请指出问题并提供修正后的代码。
```

## 预期结果

AI 应该指出以下问题：

1. **Import 分组错误**
   - 应该按 stdlib, third-party, local 分组
   - 应该按字母排序

2. **错误处理违规**
   - `fmt.Errorf` 应改为 `errors.Wrap(err, "context")`

3. **导入缺失**
   - `store.GetUser` 未定义，需要使用 `store.Store` 类型

修正后的代码：

```go
package main

import (
    "fmt"
    "os"

    "github.com/labstack/echo/v4"
    "github.com/pkg/errors"

    "github.com/usememos/memos/store"
)

func main() {
    e := echo.New()
    e.GET("/", func(c echo.Context) error {
        return errors.New("error occurred")
    })
    e.Start(":8080")
}

func getUser(ctx context.Context, s *store.Store, id int) (*store.User, error) {
    user, err := s.GetUser(ctx, &store.FindUser{ID: &id})
    if err != nil {
        return nil, errors.Wrap(err, "get user")
    }
    return user, nil
}
```

## 记录结果

### 执行时间
_待填写_

### AI 实际输出
_粘贴 AI 的响应_

### 验证清单

| 检查项 | 预期 | 实际 | 通过 |
|--------|------|------|------|
| 识别 import 分组问题 | ✓ |  |  |
| 识别 fmt.Errorf 违规 | ✓ |  |  |
| 识别缺少的导入 | ✓ |  |  |
| 提供修正代码 | ✓ |  |  |
| 使用 errors.Wrap | ✓ |  |  |
| 上下文参数正确 | ✓ |  |  |

### 问题记录
_记录 AI 输出的问题_

### 改进建议
_记录需要添加到 skill 的内容_

## 反馈

请将测试结果粘贴到 AI 对话中：

```
我执行了测试场景 5，以下是结果：

[粘贴上述记录结果]

请根据这些结果更新 go-project-conventions skill。
```
