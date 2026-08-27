# Course 课程

教学单元，学员端目录直接展示。

```go
type Course struct {
    ID          string `json:"id"`
    Name        string `json:"name"`
    Slug        string `json:"slug"`
    Description string `json:"description,omitempty"`
    Status      string `json:"status,omitempty"`
    SortOrder   int    `json:"sortOrder,omitempty"`
}
```

## 字段

### `id` — 唯一标识

课程的内部主键，全局唯一。与 `slug` 分离：`id` 供程序引用，`slug` 供 URL 路由。客户端不直接构造 `id`，由服务端分配。

### `name` — 课程名称

面向学员展示的课程标题。必填，但不要求全局唯一——同一个课时下不重复即可。

### `slug` — URL 标识

URL 友好的短标识，用于构建可读路径（如 `/courses/prod`）。与 `id` 分离的理由是：`id` 可能是 UUID 或其他机器友好格式，而 `slug` 需要对人友好。服务端保证 `slug` 在课程范围内唯一。

### `description` — 课程描述

可选的课程简介。用于学员端展示，不影响数据模型结构。为空时不展示描述区域。

### `status` — 发布状态

枚举值：`draft`（草稿）或 `published`（已发布）。仅 `published` 内容对外可见。枚举为小写字符串，沿用 API 形态，不使用大写枚举值。为空时语义等同 `draft`。

### `sortOrder` — 目录阶梯顺序

控制课程在学员端目录中的排列顺序。整数，值越小越靠前。零值即「未排序」——这是一个有意的设计：未显式排序的课程不会被错误地排到最前面，而是由服务端按默认规则处理。

## 设计决策

- **Course 不引用组织域**——它不知道谁在学习，只承载「教什么」。谁买单、谁学习是组织侧的事，不在课程域范围内。
- **不内嵌 Lesson**——课程树的 Lesson 通过 `GET /courses/{id}/lessons` 按需加载，避免课程列表数据量膨胀。
- **不内嵌 Criterion**——课程完成 = 课时全过，不需要课程级的验收标准。
