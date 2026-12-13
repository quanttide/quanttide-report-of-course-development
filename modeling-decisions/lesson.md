# Lesson 课时

## 现实映射

Lesson 映射现实世界中"一节课"。它是教学内容的最小独立组织单元——一个 Lesson 覆盖一个主题，可以独立编排和加载。

Lesson 在课程树中是中间层：向上挂载到 Course，向下包含若干 Scene。它的存在解决了两个问题：一是给课程树提供合理的层级粒度（Course 太粗，Scene 太细），二是给"一节课 45 分钟"这个教学节奏提供对齐点。

## 模型关系

Lesson 向上通过 `courseId` 挂载到 Course，向下通过 `scenes` 引用 Scene。课程树的层级清晰：Course 管组织，Lesson 管内容，Scene 管互动。

Lesson 不持有 `criteria` 字段。课时级的验收标准通过 API 路由（`GET /lessons/{lessonId}/criteria`）关联，不在实体层面建立硬链接。这保持了 Lesson 的简洁——它只关心"包含哪些场景"，不关心"怎么验收"。

## 字段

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

**`id`** — 唯一标识。课时的内部主键，UUID，全局唯一。

**`courseId`** — 所属课程。指向父级 Course 的外键。课时通过此字段挂载到课程下，构成 `Course → Lesson` 的包含关系。

**`name`** — 课时名称。面向学员展示的课时标识，必填。`name` 本身符合 slug 标准，兼具可读路径和编排用途，不需要额外的 `slug` 字段。

**`title`** — 课时标题。面向学员展示的课时名称，必填。与 `name` 的区别是：`name` 兼任 slug 和编排用途，`title` 纯粹用于展示。

**`description`** — 课时描述。可选的课时简介。为空时不展示描述区域。

**`status`** — 发布状态。枚举值：`draft` 或 `published`。仅 `published` 课时对外可见。为空时语义等同 `draft`。

**`scenes`** — 场景列表。引用场景 ID 列表，构成 `Lesson → Scene` 的包含关系。通过 `GET /lessons/{id}/scenes` 按需加载。

## API

| 路由 | 用途 |
|------|------|
| `GET /lessons` | 课时全局列表 |
| `POST /lessons` | 创建课时 |
| `GET /lessons/{id}` | 课时详情 |
| `PUT /lessons/{id}` | 更新课时 |
| `DELETE /lessons/{id}` | 删除课时 |
| `GET /courses/{courseId}/lessons` | 课程下课时列表 |
| `POST /courses/{courseId}/lessons` | 课程下创建课时 |

## 示例

```json
{
  "id": "less-1",
  "courseId": "prod",
  "name": "创立故事",
  "title": "创立故事",
  "description": "了解 Vibe Coding 与课程形态",
  "status": "published",
  "scenes": ["scen-1"]
}
```
