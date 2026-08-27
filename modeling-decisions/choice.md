# Choice 分支选项

## 现实映射

Choice 映射现实世界中「一个选择点」。它是 Scene 内嵌的值对象，描述「选了之后去哪」。

Choice 是课程树分支的唯一出口。空 `choices` 数组表示终结场景——这个场景没有后续分支，课程到此结束。Choice 不承载条件判断（那由应用层处理），只描述跳转目标。

## 模型关系

Choice 内嵌于 Scene，没有独立的生命周期。它随 Scene 创建、随 Scene 删除、随 Scene 更新。

Choice 只做「跳转」，不承载「条件判断」。条件逻辑由应用层处理，不在数据模型中表达。Choice 只描述「选了之后去哪」，不描述「为什么能选」。这保持了数据模型的简洁性，把复杂的条件逻辑留给应用层。

## 字段

```go
type Choice struct {
    Label         string `json:"label"`
    TargetSceneID string `json:"targetSceneId"`
}
```

**`label`** — 选项标签。面向学员展示的选项文本。应简洁明确，如「继续学习」「跳过练习」。

**`targetSceneId`** — 目标场景 ID。用户选择此选项后，客户端跳转到对应场景。空 `choices` 数组（而非某个 Choice 的 `targetSceneId` 为空）表示终结场景——这是课程树分支的唯一出口。每个 Choice 必须指向一个有效的目标场景，`targetSceneId` 不可为空。
