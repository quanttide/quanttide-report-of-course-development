# Scene 场景

## 现实映射

Scene 映射现实世界中"一段可交互的视频"。它是学员实际观看和互动的基本单元——每个 Scene 是一个视频片段，可能带有操作步骤和分支选择。

Scene 是课程树的叶子层，也是内容的最终交付形态。它的核心载体是内容地址（`content`），指向视频或其它可播放资源。Scene 的设计体现了"视频即内容"的理念：没有内容的场景不构成场景。

## 模型关系

Scene 向上通过 `lessonId` 挂载到 Lesson，通过课时子路由按需加载（`GET /lessons/{lessonId}/scenes`）。一个 Lesson 可能有十几个场景，全部展开会导致课程树响应过大，所以场景按需加载。

Scene 内嵌 Step（操作步骤）和 Choice（分支选项）两个值对象。内嵌的理由：Step 和 Choice 没有独立的生命周期——它们随 Scene 创建、随 Scene 删除、随 Scene 更新。给它们独立的 ID 和 CRUD 路由只会增加复杂性。

Scene 以 `criteria` 字段引用验收标准 ID 列表。引用制让标准的变更只需改 Criterion 实体本身，不会出现数据冗余和变更不一致。

## 值对象

### Step

```go
type Step struct {
    Order       int    `json:"order"`
    Description string `json:"description"`
}
```

**`order`** — 步骤序号。从 1 开始，值越小越先执行。客户端按 `order` 排序后依次展示。

**`description`** — 步骤内容。面向学员展示的文字描述。应简洁明确，一个步骤只描述一个动作。

### Choice

```go
type Choice struct {
    Label         string `json:"label"`
    TargetSceneID string `json:"targetSceneId"`
}
```

**`label`** — 选项标签。面向学员展示的选项文本。应简洁明确，如"继续学习""跳过练习"。

**`targetSceneId`** — 目标场景 ID。用户选择此选项后，客户端跳转到对应场景。空 `choices` 数组（而非某个 Choice 的 `targetSceneId` 为空）表示终结场景——这是课程树分支的唯一出口。

## 字段

```go
type Scene struct {
    ID        string   `json:"id"`
    LessonID  string   `json:"lessonId"`
    Name      string   `json:"name"`
    Title     string   `json:"title,omitempty"`
    Content   string   `json:"content"`
    Steps     []Step   `json:"steps,omitempty"`
    Choices   []Choice `json:"choices"`
    Criteria  []string `json:"criteria,omitempty"`
}
```

**`id`** — 唯一标识。场景的内部主键，UUID，全局唯一。

**`lessonId`** — 所属课时。指向父级 Lesson 的外键。

**`name`** — 场景名称。面向学员展示的场景标识，必填。`name` 本身符合 slug 标准，兼具可读路径和编排用途，不需要额外的 `slug` 字段。

**`title`** — 场景标题。可选的场景名称。有些场景只需要视频和分支，不需要额外的标题展示。

**`content`** — 内容地址。场景的核心载体，必填。指向内容资源的完整 URL，客户端直接加载播放。命名为 `content` 而非 `videoUrl`，是因为内容不一定是视频，也可能是其它可播放资源。

**`steps`** — 操作步骤列表。可选，类型为 `Step[]`。不是所有场景都需要操作步骤——纯观看型场景可以省略。

**`choices`** — 分支选项。契约上始终存在（必填），类型为 `Choice[]`。空数组表示终结场景。必填的理由：空数组和"字段缺失"在语义上不同——空数组表示"没有分支"，字段缺失表示"契约不完整"。

**`criteria`** — 本场景验收标准引用。引用验收标准 ID 列表，不内嵌 Criterion 实体。每步判定看场景级标准；课时总验收 = 场景全过 + 跨场景约束。

## API

| 路由 | 用途 |
|------|------|
| `GET /scenes/{id}` | 场景详情 |
| `PUT /scenes/{id}` | 更新场景 |
| `DELETE /scenes/{id}` | 删除场景 |
| `GET /lessons/{lessonId}/scenes` | 课时下场景列表 |
| `POST /lessons/{lessonId}/scenes` | 课时下创建场景 |

## 示例

```json
{
  "id": "scen-1",
  "lessonId": "less-1",
  "name": "open",
  "title": "开场",
  "content": "https://example.com/open.mp4",
  "steps": [{"order": 1, "description": "启动 Zed"}],
  "choices": [],
  "criteria": ["cri-1"]
}
```
