# Scene 场景

视频片段，互动课时的基本单元。

```go
type Scene struct {
    ID        string   `json:"id"`
    LessonID  string   `json:"lessonId"`
    Title     string   `json:"title,omitempty"`
    Slug      string   `json:"slug"`
    VideoURL  string   `json:"videoUrl"`
    Steps     []Step   `json:"steps,omitempty"`
    VerifyTip string   `json:"verifyTip,omitempty"`
    Choices   []Choice `json:"choices"`
    Criteria  []string `json:"criteria,omitempty"`
}
```

## 字段

### `id` — 唯一标识

场景的内部主键，全局唯一。与 `slug` 分离，理由同 Course。

### `lessonId` — 所属课时

指向父级 Lesson 的外键。场景通过此字段挂载到课时下，构成 `Lesson → Scene` 的按需加载关系。服务端以此字段做子资源路由（`GET /lessons/{lessonId}/scenes`）。

### `title` — 场景标题

可选的场景名称。与 Course 和 Lesson 不同，Scene 的 `title` 不是必填——有些场景只需要视频和分支，不需要额外的标题展示。

### `slug` — URL 标识

URL 友好的短标识。必填，服务端保证 `slug` 在场景范围内唯一。

### `videoUrl` — 本段视频地址

场景的核心载体就是视频，因此 `videoUrl` 是必填字段。指向视频资源的完整 URL，客户端直接加载播放。

### `steps` — 操作步骤列表

可选的步骤列表，类型为 `Step[]`。不是所有场景都需要操作步骤——纯观看型场景可以省略。有步骤的场景通常是「跟着做」型的互动场景。

### `verifyTip` — 验证方式提示

可选的验证提示文本。用于告诉学员「怎么确认自己做对了」。与 Criterion 的区别是：`verifyTip` 是给人看的提示文字，Criterion 是给系统用的判定规则。

### `choices` — 分支选项

契约上始终存在（必填），类型为 `Choice[]`。空数组表示终结场景——这是课程树分支的唯一出口。客户端解析时不需要区分「字段缺失」和「无分支」，保证了契约的一致性。

### `criteria` — 本场景验收标准引用

引用验收标准 ID 列表，不内嵌 Criterion 实体。每步判定看场景级标准；课时总验收 = 场景全过 + 跨场景约束。引用制理由同 Lesson。

## 设计决策

- **Scene 不内嵌于课程树**——通过 `GET /lessons/{lessonId}/scenes` 按需加载，避免课程树数据量膨胀。一个课时可能有十几个场景，全部展开会导致课程列表响应过大。
- **`choices` 契约必填**——空数组和「字段缺失」在语义上是不同的：空数组表示「这个场景没有分支，是终结场景」；字段缺失表示「契约不完整」。必填保证了客户端的解析逻辑统一。
- **`videoUrl` 必填**——场景的核心载体是视频。没有视频的场景不构成场景，这是场景与 Step 的本质区别。
- **`title` 可选**——有些场景只需要视频和分支，不需要额外的标题展示。这比强制要求标题更灵活。
- **`verifyTip` 与 Criterion 分离**——`verifyTip` 是给人看的提示文字，Criterion 是给系统用的判定规则。两者职责不同，不应混为一谈。
