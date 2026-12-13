# Criterion 验收标准

## 现实映射

Criterion 映射现实世界中"什么算学会了"。它是跨领域对接的原子单元——课程研发阶段定义标准，学习云完成记录直连同一 ID。

Criterion 的独特之处在于它是"聚合外引用"：它不属于 Course-Lesson-Scene 这棵树，而是被这棵树引用。这种设计让验收标准可以独立演进，不被课程树的层级结构束缚。

## 模型关系

Criterion 被 Scene 以 `criteria` 字段引用，也被 Lesson 通过 API 路由（`GET /lessons/{lessonId}/criteria`）关联。多个 Scene 或 Lesson 可以引用同一个 Criterion——变更时只需改 Criterion 实体本身。

Criterion 的粒度通过 `sceneId` 区分：有值表示场景级标准（用于"每步判定"），为空表示课时级标准（用于"跨场景约束"）。两条粒度共用同一实体，避免了两张表的复杂性。

跨域关系：学习云完成记录的 `criterion_id` 直连 Criterion 的 `id`——无本地副本、无映射表、无注册快照。这保证了单一事实源：验收标准只在课程云定义。

## 字段

```go
type Criterion struct {
    ID          string `json:"id"`
    SceneID     string `json:"sceneId,omitempty"`
    Title       string `json:"title"`
    Description string `json:"description"`
}
```

**`id`** — 唯一标识。验收标准的内部主键，UUID，全局唯一。学习云完成记录的 `criterion_id` 直连此 ID——这是跨域对接的锚点。

**`sceneId`** — 所属场景。可选字段。有值时表示场景级标准，为空时表示课时级标准。

**`title`** — 标准名称。人类可读的验收标准名称，用于展示与检索，必填。不要求全局唯一——同一个课时下不重复即可。

**`description`** — 判定规则。描述"什么算做对"的判定规则，必填，是验收标准的核心内容。

## API

| 路由 | 用途 |
|------|------|
| `GET /criteria` | 验收标准全局列表 |
| `GET /criteria/{id}` | 验收标准详情 |
| `POST /criteria` | 创建验收标准 |
| `PUT /criteria/{id}` | 更新验收标准 |
| `DELETE /criteria/{id}` | 删除验收标准 |
| `GET /scenes/{sceneId}/criteria` | 场景下验收标准列表 |
| `POST /scenes/{sceneId}/criteria` | 场景下创建验收标准 |

## 示例

```json
{
  "id": "cri-1",
  "sceneId": "scen-1",
  "title": "会连接 Zed",
  "description": "Zed 启动且可编辑文件"
}
```
