# Step 步骤

## 现实映射

Step 映射现实世界中「做一个动作」。它是 Scene 内嵌的值对象，不独立存在——步骤的标识就是「场景 + 序号」。

Step 的存在是为了给互动场景提供操作指引：学员看完视频后，需要按顺序完成一系列动作。纯观看型场景不需要 Step，所以它是可选的。

## 模型关系

Step 内嵌于 Scene，没有独立的生命周期。它随 Scene 创建、随 Scene 删除、随 Scene 更新。给 Step 独立的 ID 和 CRUD 路由只会增加复杂性，没有实际收益。

Step 只有两个字段，职责极其单一：描述「做什么」。验收标准由 Scene 的 `criteria` 引用，分支逻辑由 Scene 的 `choices` 承载。Step 不需要承担额外职责。

## 字段

```go
type Step struct {
    Order       int    `json:"order"`
    Description string `json:"description"`
}
```

**`order`** — 步骤序号。从 1 开始，值越小越先执行。客户端按 `order` 排序后依次展示。从 1 开始而非 0，因为步骤序号面向学员展示，「第 0 步」在语义上不自然。

**`description`** — 步骤内容。面向学员展示的文字描述。应简洁明确，一个步骤只描述一个动作。
