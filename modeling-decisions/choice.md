# Choice 分支选项

场景内的分支选项，用户选择后跳转到目标场景。

```go
type Choice struct {
    Label         string `json:"label"`
    TargetSceneID string `json:"targetSceneId"`
}
```

## 字段

### `label` — 选项标签

面向学员展示的选项文本。应简洁明确，如「继续学习」「跳过练习」。

### `targetSceneId` — 目标场景 ID

跳转目标场景的 ID。用户选择此选项后，客户端跳转到对应场景。空 `choices` 数组（而非某个 Choice 的 `targetSceneId` 为空）表示终结场景——这是课程树分支的唯一出口。

## 设计决策

- **Choice 是 Scene 的内嵌子实体**——不独立存在，没有自己的 `id`。选项的标识就是「场景 + 标签」的组合，不需要全局主键。理由同 Step。
- **只做「跳转」，不承载「条件判断」**——条件逻辑由应用层处理，不在数据模型中表达。Choice 只描述「选了之后去哪」，不描述「为什么能选」。这保持了数据模型的简洁性，把复杂的条件逻辑留给应用层。
- **`targetSceneId` 不可为空**——每个 Choice 必须指向一个有效的目标场景。如果某个选项不应该跳转，那它不应该作为 Choice 存在。终结场景通过空 `choices` 数组表达，而不是通过某个 Choice 的 `targetSceneId` 为空。
- **`label` 不要求唯一**——同一个场景下可以有同名的选项（虽然实践中不太可能）。唯一性由 `label` + `targetSceneId` 的组合保证。
