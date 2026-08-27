# Criterion 验收标准

跨领域对接的原子单元。由课程研发阶段定义，学习云完成记录的 `criterion_id` 直连本实体 ID。

```go
type Criterion struct {
    ID          string `json:"id"`
    LessonID    string `json:"lessonId"`
    SceneID     string `json:"sceneId,omitempty"`
    Title       string `json:"title"`
    Description string `json:"description"`
}
```

## 字段

### `id` — 唯一标识

验收标准的内部主键，全局唯一。学习云完成记录的 `criterion_id` 直连此 ID——这是跨域对接的锚点。

### `lessonId` — 所属课时

指向父级 Lesson 的外键。验收标准通过此字段挂载到课时下。一个课时下的所有验收标准（无论场景级还是课时级）都通过此字段关联。

### `sceneId` — 所属场景

可选字段。有值时表示场景级标准，为空时表示课时级标准。两条粒度共用同一实体，避免为课时级和场景级各建一张表。场景级标准用于「每步判定」，课时级标准用于「跨场景约束」（如安全/合规）。

### `title` — 标准名称

人类可读的验收标准名称，用于展示与检索。必填，但不要求全局唯一——同一个课时下不重复即可。命名风格应简洁明确，如「会连接 Zed」「能独立完成部署」。

### `description` — 判定规则

描述「什么算做对」的判定规则。必填，是验收标准的核心内容。与 `title` 的区别是：`title` 是名称，`description` 是规则。例如 `title` 为「会连接 Zed」，`description` 为「Zed 启动且可编辑文件」。

## 设计决策

- **单一事实源在课程域**——验收标准只在课程云定义。学习云只持引用（`criterion_id`），不持副本，不设映射表。这保证了验收标准变更时只需改一处，不会出现课程云改了但学习云还是旧版本的情况。
- **`sceneId` 可选区分粒度**——场景级标准用于「每步判定」，课时级标准用于「跨场景约束」。两条粒度共用同一实体，避免了两张表的复杂性。判断逻辑简单：`sceneId` 有值就是场景级，没有就是课时级。
- **不内嵌于 Lesson 或 Scene**——验收标准可能被多个课时或场景共享，内嵌会导致数据冗余。引用制让 `criteria` 列表只存 ID，变更时只需改 Criterion 实体本身。
- **`title` 非全局唯一**——验收标准的唯一性由 `id` 保证。`title` 是给人看的，允许不同课时下有同名的标准（如多个课时都有「会连接 Zed」）。
