# Step 步骤

场景内的操作步骤。

```go
type Step struct {
    Order       int    `json:"order"`
    Description string `json:"description"`
}
```

## 字段

### `order` — 步骤序号

步骤的执行顺序，从 1 开始。整数，值越小越先执行。客户端按 `order` 排序后依次展示。

### `description` — 步骤内容

步骤的文字描述，面向学员展示。应简洁明确，一个步骤只描述一个动作。

## 设计决策

- **Step 是 Scene 的内嵌子实体**——不独立存在，没有自己的 `id`。步骤的标识就是「场景 + 序号」的组合，不需要全局主键。这简化了数据模型：Step 不需要单独的 CRUD 路由，也不需要外键关联。
- **只有两个字段**——Step 的职责非常单一：描述「做什么」。验收标准由 Scene 的 `criteria` 引用。Step 不需要承担额外职责。
- **`order` 从 1 开始**——而不是从 0 开始，因为步骤序号面向学员展示，「第 0 步」在语义上不自然。
