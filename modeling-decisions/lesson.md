# Lesson 课时

教学内容的最小组织单元，归属课程。

```go
type Lesson struct {
    ID          string   `json:"id"`
    CourseID    string   `json:"courseId"`
    Name        string   `json:"name"`
    Title       string   `json:"title"`
    Description string   `json:"description,omitempty"`
    Status      string   `json:"status,omitempty"`
    Scenes      []string `json:"scenes,omitempty"`
}
```

## 字段

### `id` — 唯一标识

课时的内部主键，UUID，全局唯一。

### `courseId` — 所属课程

指向父级 Course 的外键。课时通过此字段挂载到课程下，构成 `Course → Lesson` 的包含关系。服务端以此字段做子资源路由（`GET /courses/{courseId}/lessons`）。

### `name` — 课时名称

面向学员展示的课时标识，必填。`name` 本身符合 slug 标准，兼具可读路径和编排用途，不需要额外的 `slug` 字段。

### `title` — 课时标题

面向学员展示的课时名称，必填。与 `name` 的区别是：`name` 兼任 slug 和编排用途，`title` 纯粹用于展示。

### `description` — 课时描述

可选的课时简介。为空时不展示描述区域。

### `status` — 发布状态

枚举值：`draft` 或 `published`。仅 `published` 课时对外可见。为空时语义等同 `draft`。

### `scenes` — 场景列表

引用场景 ID 列表，构成 `Lesson → Scene` 的包含关系。通过 `GET /lessons/{id}/scenes` 按需加载，避免课程树数据量膨胀。

## 设计决策

- **Lesson 是课程树的中间层**——向上通过 `courseId` 挂载到 Course，向下通过 `scenes` 引用 Scene。课程树的层级清晰：Course 管组织，Lesson 管内容，Scene 管互动。
- **`name` + `title` 双字段**——`name` 兼任 slug 和编排用途，`title` 纯粹用于展示。两者职责不同：`name` 面向路由和排序，`title` 面向学员视觉呈现。
- **`scenes` 引用制而非内嵌**——一个课时可能有十几个场景，全部展开会导致课程树响应过大。引用制让场景按需加载。
- **不内嵌 Criterion**——验收标准通过独立的 Criterion 实体管理，Lesson 不持有 `criteria` 字段。课时级的验收标准通过 API 路由（`GET /lessons/{lessonId}/criteria`）关联。
