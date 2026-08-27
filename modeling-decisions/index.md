# 建模决策

基于 [course-toolkit](https://github.com/quanttide/quanttide-course-toolkit)（`packages/default/`）的 Go 包定义与[课程域规格](../../../docs/specification/course/)（`docs/specification/`），逐实体解释字段设计与关键取舍。

## 总体决策

### 三级课程树

课程域只保留 `Course → Lesson → Scene` 三级，废弃旧模型中的 Program（专业）和 Phase（阶段）。旧六级模型过度嵌套，实际课程研发中专业和阶段的区分并不稳定——需要更粗粒度的组织维度时，再以独立实体引入，而不是预设在核心树里。

### CamelCase 契约

所有字段名采用服务端 API 的 `camelCase`（如 `courseId`、`content`），各语言 SDK 与 API 字段一一对应，不做转换层。Python 侧用 Pydantic `alias` 在序列化边界桥接 `snake_case` ↔ `camelCase`，Go 和 Dart 直接使用 camelCase。

### Criterion 引用制

Lesson 和 Scene 以 `criteria` 字段引用验收标准 ID 列表，不内嵌 Criterion 实体。学习云完成记录的 `criterion_id` 直连同一 ID，无本地副本、无映射表。验收标准的单一事实源只在课程云。

### 三语言实现对照

三个语言包的模型定义保持字段级对齐，实现策略因语言特性而异：

| 维度 | Go | Python | Dart |
|------|-----|--------|------|
| 基础结构 | 结构体（`struct`） | Pydantic `BaseModel`（frozen） | 普通 `class` |
| 不可变性 | 无强制（结构体可变） | `frozen=True` 强制不可变 | `final` 字段 |
| JSON 标签 | `json:"fieldName"` | `Field(alias="fieldName")` | 手写 `fromJson` / `toJson` |
| 必填/可选 | 指针类型表可选 | `Optional[T]` + 默认值 | `T?` + 默认值 |
| 子实体 | 切片类型 | `list[T]` | `List<T>` |
| 序列化 | `encoding/json` 内建 | Pydantic 内建 | 手写 `fromJson` / `toJson` |

Go 包是唯一事实源——各语言 SDK 与服务端实现均与其对齐。Python 用 `frozen=True` 保证实例不可变，与 Go 的值语义对齐。Dart 手写序列化是因为 Flutter 生态中 `json_serializable` 需要代码生成步骤，手写更直接。三语言的 JSON 字段名完全一致（camelCase），确保 API 契约的跨语言一致性。

### name 兼任 slug

Course、Lesson、Scene 均有 `name` 字段，本身符合 slug 标准，既可用于构建可读路径，也可用于排序编排，不需要额外的 `slug` 字段。Lesson 和 Scene 的 `title` 仅用于展示，不兼任 slug。

## 实体清单

| 实体 | 文件 | 职责 |
|------|------|------|
| Course | [course.md](./course.md) | 课程，教学单元 |
| Lesson | [lesson.md](./lesson.md) | 课时，教学内容的最小组织单元 |
| Scene | [scene.md](./scene.md) | 场景，课时的互动视频片段 |
| Criterion | [criterion.md](./criterion.md) | 验收标准，跨领域对接的原子单元 |
| Step | [step.md](./step.md) | 步骤，场景内的操作步骤 |
| Choice | [choice.md](./choice.md) | 分支选项，场景内的跳转决策 |
