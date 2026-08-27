# 考核模型：评分模式切换

## 决策背景

不同课程场景对考核的需求差异很大：

- **实操型课程**（如 Vibe Coding）：功能跑通就算过，只需要二元判定。
- **理论型课程**（如校企合作课程）：需要评分标准、分数档、连续评分。

如果只支持一种模式，要么实操课程被迫填无意义的分数，要么理论课程无法表达评分细则。

## 选择了什么

Assessment 模型支持 `gradingMode` 字段切换评分模式：

- **`pass_fail`**：二元考核，只显示 `passed`（true/false），隐藏 `maxScore`、`score`。
- **`numeric`**：连续评分，显示 `maxScore`、`passingScore`、`score`、评分标准。

```json
{
  "gradingMode": "pass_fail",
  "passed": true
}
```

```json
{
  "gradingMode": "numeric",
  "maxScore": 100,
  "passingScore": 60,
  "score": 85
}
```

## 放弃了什么

- **只做 numeric 模式**——实操课程不需要分数，强制填写反而增加负担。
- **只做 pass_fail 模式**——理论课程需要连续评分，二元判定不够用。
- **为每种模式做独立模型**——底层数据结构高度重叠，只是展示层不同。

## 为什么这样选

1. **同一套模型，不同场景只显示需要的东西**——避免为每种考核场景维护独立数据结构。
2. **与双场景（Student / University）设计对齐**——Student 场景天然适合 pass_fail，University 场景天然适合 numeric，一个字段搞定适配。
3. **向后兼容**——`gradingMode` 为空时语义等同 `pass_fail`，老数据不需要迁移。

## 影响范围

- 数据模型：Assessment 新增 `gradingMode` 字段
- Studio UI：根据 `gradingMode` 动态显示/隐藏评分相关字段
- 学习云：完成记录根据模式决定是否携带分数
