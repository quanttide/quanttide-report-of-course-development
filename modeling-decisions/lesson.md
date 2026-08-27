# Lesson 课时

教学内容的最小组织单元，归属课程。

```go
type Lesson struct {
    ID          string   `json:"id"`
    CourseID    string   `json:"courseId"`
    Title       string   `json:"title"`
    Description string   `json:"description,omitempty"`
    Duration    int      `json:"duration,omitempty"`
    Status      string   `json:"status,omitempty"`
    Criteria    []string `json:"criteria,omitempty"`
}
```

## 字段

### `id` — 唯一标识

课时的内部主键，UUID，全局唯一。

### `courseId` — 所属课程

指向父级 Course 的外键。课时通过此字段挂载到课程下，构成 `Course → Lesson` 的包含关系。服务端以此字段做子资源路由（`GET /courses/{courseId}/lessons`）。

### `title` — 课时标题

面向学员展示的课时名称，必填。

### `description` — 课时描述

可选的课时简介。为空时不展示描述区域。

### `duration` — 课时时长

单位为分钟，默认 45。这是对齐实际教学节奏的经验值——一节课 45 分钟是常见的教学单元时长。客户端可用此字段做进度预估和时间规划。

### `status` — 发布状态

枚举值：`draft` 或 `published`。仅 `published` 课时对外可见。为空时语义等同 `draft`。

### `criteria` — 课时总验收标准引用

引用验收标准 ID 列表，不内嵌 Criterion 实体。课时总验收 = 全部场景标准通过 + 跨场景约束（如安全/合规），两条链路共用同一 Criterion 清单。引用制保证了验收标准的单一事实源只在课程云。

## 设计决策

- **Lesson 是课程树的中间层**——向上通过 `courseId` 挂载到 Course，向下通过场景子路由加载 Scene。课程树的层级清晰：Course 管组织，Lesson 管内容，Scene 管互动。
- **`duration` 是经验值而非精确值**——实际教学时长可能因学员而异，这个字段提供的是「预期时长」，不是「强制时长」。
- **`criteria` 引用制而非内嵌**——验收标准可能被多个课时或场景共享，内嵌会导致数据冗余和变更不一致。引用制让验收标准的变更只需改一处。
