# Course 课程

教学单元，学员端目录直接展示。

```go
type Course struct {
    ID          string   `json:"id"`
    Name        string   `json:"name"`
    Description string   `json:"description,omitempty"`
    Status      string   `json:"status,omitempty"`
    Lessons     []string `json:"lessons,omitempty"`
}
```

## 字段

### `id` — 唯一标识

课程的内部主键，UUID，全局唯一。客户端不直接构造 `id`，由服务端分配。

### `name` — 课程名称

面向学员展示的课程标题，必填。`name` 本身符合 slug 标准，兼具可读路径和编排用途，不需要额外的 `slug` 字段。

### `description` — 课程描述

可选的课程简介。用于学员端展示，不影响数据模型结构。为空时不展示描述区域。

### `status` — 发布状态

枚举值：`draft`（草稿）或 `published`（已发布）。仅 `published` 内容对外可见。枚举为小写字符串，沿用 API 形态，不使用大写枚举值。为空时语义等同 `draft`。

### `lessons` — 课时列表

引用课时 ID 列表，构成 `Course → Lesson` 的包含关系。通过 `GET /courses/{id}/lessons` 按需加载，避免课程列表数据量膨胀。

## 设计决策

- **Course 不引用组织域**——它不知道谁在学习，只承载「教什么」。谁买单、谁学习是组织侧的事，不在课程域范围内。
- **`lessons` 引用制而非内嵌**——课程树的 Lesson 通过 ID 列表引用，按需加载。避免课程列表响应膨胀，一个课程可能有十几个课时，全部展开会导致数据量过大。
- **不内嵌 Criterion**——课程完成 = 课时全过，不需要课程级的验收标准。
