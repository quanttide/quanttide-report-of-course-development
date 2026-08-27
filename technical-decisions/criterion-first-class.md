# 验收标准是一等实体

> 决策阶段：第一阶段 — 模型从哪里来

## 决策问题

它挂在树上的哪个位置可以缺省？"名称"和"判定规则"为何拆成两个字段？

## 决策要点

### 一等实体地位

Criterion 是独立的一等实体，有自己的全局 ID，不依附于任何 Course / Lesson / Scene 层级。

### 挂接方式

Lesson 和 Scene 以 `criteria` 字段引用 Criterion ID 列表（引用制），而非内嵌 Criterion 实体。一个 Criterion 可以被多个 Lesson 或 Scene 引用。

### "名称"与"判定规则"拆分

- **name**：面向学员的验收标准名称，描述性
- **rule**：判定规则，面向系统和评审者的结构化描述

拆分的理由：同一个判定规则可能有多种表述方式，name 和 rule 的受众不同、变更频率不同。name 可以随文案迭代，rule 保持稳定。

### 缺省规则

Criterion 可以不挂在任何树上——它作为独立实体存在，由 Lesson/Scene 按需引用。这种设计允许验收标准跨课程复用，也允许先定义标准再组织课程。

## 相关代码

- Criterion struct 定义（独立于 Course / Lesson / Scene）
- Lesson / Scene 的 `criteria` 字段（`[]string`，存储 Criterion ID）

## 复盘提示

- 哪些 Criterion 被多个课程复用过？
- name 和 rule 的变更频率差异有多大？
