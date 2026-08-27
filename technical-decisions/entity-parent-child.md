# 实体的父子挂接方式

> 决策阶段：第一阶段 — 模型从哪里来

## 决策问题

子实体靠什么字段找到父级？为什么不是父级内嵌子级数组？

## 决策要点

### 引用 vs 内嵌

子实体通过字段引用父级 ID，而非父级内嵌子级数组。Lesson 有 `courseId` 指向所属 Course，Scene 有 `lessonId` 指向所属 Lesson。

### 为什么不用内嵌数组

- **独立性**：Lesson 和 Scene 可以独立存在、独立序列化、独立传输
- **灵活性**：支持子实体跨父级重组（如将一个 Lesson 从 Course A 移到 Course B）
- **一致性**：与 Criterion 的引用制保持一致——所有跨实体关联都用 ID 引用

### 例外：内嵌子实体

Step 和 Choice 是例外——它们内嵌在 Scene 中，没有独立 ID，生命周期完全绑定 Scene。这是因为 Step 和 Choice 的语义依附于场景，不具备跨场景复用的需求。

## 相关代码

- Lesson struct 中的 `CourseId` 字段
- Scene struct 中的 `LessonId` 字段
- Scene struct 中的 `Steps` 和 `Choices` 内嵌切片

## 复盘提示

- 什么条件下选择引用、什么条件下选择内嵌？
- 内嵌子实体的 ID 策略是什么？
