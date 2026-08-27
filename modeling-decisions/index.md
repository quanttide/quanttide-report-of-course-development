# 建模决策

基于[课程域规格](../../../docs/specification/)（`docs/specification/`），从模型层解释每个实体对现实世界的映射、模型间关系，以及字段取舍。

## 领域边界

课程域定义「教什么、用什么教」。谁买单、谁学习是组织侧的事；谁来教是教学实施的事。课程域只关心内容本身。

## 模型总览

课程域用一棵三级树描述教学内容，加一个独立的验收标准体系：

```
Course（聚合根）
├── Lesson
│   ├── Scene
│   │   ├── Step（值对象）
│   │   └── Choice（值对象）
│   └── Criterion（引用）
└── Criterion（引用）
```

## 逐模型分析

### Course — 教学单元

Course 映射现实世界中「一门课」。它是学员端目录直接展示的最高层级组织单位，回答「教什么」这个问题的最粗粒度。

Course 不关心谁在学、谁在教，也不关心具体怎么教——它只承载「这是一个教学单元，叫做什么，包含哪些课时」。这种边界划分让 Course 保持简单：它是一个容器，不是一个流程。

### Lesson — 教学内容的最小组织单元

Lesson 映射现实世界中「一节课」。它是教学内容的最小独立组织单元——一个 Lesson 覆盖一个主题，可以独立编排和加载。

Lesson 在课程树中是中间层：向上挂载到 Course，向下包含若干 Scene。它的存在解决了两个问题：一是给课程树提供合理的层级粒度（Course 太粗，Scene 太细），二是给「一节课 45 分钟」这个教学节奏提供对齐点。

### Scene — 互动视频片段

Scene 映射现实世界中「一段可交互的视频」。它是学员实际观看和互动的基本单元——每个 Scene 是一个视频片段，可能带有操作步骤和分支选择。

Scene 是课程树的叶子层，也是内容的最终交付形态。它的核心载体是内容地址（`content`），指向视频或其它可播放资源。Scene 的设计体现了「视频即内容」的理念：没有内容的场景不构成场景。

### Criterion — 验收标准

Criterion 映射现实世界中「什么算学会了」。它是跨领域对接的原子单元——课程研发阶段定义标准，学习云完成记录直连同一 ID。

Criterion 的独特之处在于它是「聚合外引用」：它不属于 Course-Lesson-Scene 这棵树，而是被这棵树引用。这种设计让验收标准可以独立演进，不被课程树的层级结构束缚。多个课时或场景可以引用同一个 Criterion，变更时只需改一处。

### Step — 操作步骤（值对象）

Step 映射现实世界中「做一个动作」。它是 Scene 内嵌的值对象，不独立存在——步骤的标识就是「场景 + 序号」。

Step 的存在是为了给互动场景提供操作指引：学员看完视频后，需要按顺序完成一系列动作。纯观看型场景不需要 Step，所以它是可选的。

### Choice — 分支选项（值对象）

Choice 映射现实世界中「一个选择点」。它是 Scene 内嵌的值对象，描述「选了之后去哪」。

Choice 是课程树分支的唯一出口。空 `choices` 数组表示终结场景——这个场景没有后续分支，课程到此结束。Choice 不承载条件判断（那由应用层处理），只描述跳转目标。

## 模型间关系

### 包含关系：Course → Lesson → Scene

课程树是三级包含关系，通过 ID 列表引用而非内嵌：

- Course 持有 `lessons` 列表（Lesson ID）
- Lesson 持有 `scenes` 列表（Scene ID）

引用制的理由：一个 Course 可能有十几个 Lesson，一个 Lesson 可能有十几个 Scene。全部内嵌会导致课程列表响应膨胀。引用制让下级内容按需加载——学员点进某个 Course 才加载它的 Lesson，点进某个 Lesson 才加载它的 Scene。

### 内嵌关系：Scene → Step、Scene → Choice

Step 和 Choice 是值对象，内嵌于 Scene，不独立存在：

- Step 按 `order` 排序，描述「做什么」
- Choice 按数组顺序展示，描述「选了之后去哪」

内嵌的理由：Step 和 Choice 没有独立的生命周期——它们随 Scene 创建、随 Scene 删除、随 Scene 更新。给它们独立的 ID 和 CRUD 路由只会增加复杂性，没有实际收益。

### 引用关系：Scene → Criterion

Scene 以 `criteria` 字段引用验收标准 ID 列表，不内嵌 Criterion 实体：

```
Scene.criteria → Criterion.id
```

引用制的理由：验收标准可能被多个 Scene 或 Lesson 共享（如「会连接 Zed」可能出现在多个场景中）。内嵌会导致数据冗余和变更不一致——改一个标准需要改所有内嵌它的地方。引用制让标准的变更只需改 Criterion 实体本身。

Criterion 的粒度通过 `sceneId` 区分：

- `sceneId` 有值 → 场景级标准，用于「每步判定」
- `sceneId` 为空 → 课时级标准，用于「跨场景约束」（如安全/合规）

### 跨域关系：Criterion → 学习云

Criterion 是课程域和学习域的对接点。课程云定义标准，学习云完成记录的 `criterion_id` 直连同一 ID：

```
学习云.criterion_id → 课程云.Criterion.id
```

无本地副本、无映射表、无注册快照。这保证了单一事实源：验收标准只在课程云定义，学习云只持引用。变更时只需改一处，不会出现课程云改了但学习云还是旧版本的情况。

## 字段取舍

### name 三实体通用

Course、Lesson、Scene 均有 `name` 字段，本身符合 slug 标准，兼具可读路径和编排用途。不需要额外的 `slug` 字段——`name` 一个字段同时服务于路由、排序和展示。

Lesson 和 Scene 额外有 `title` 字段，纯粹用于学员视觉呈现。`name` 面向机器（路由、排序），`title` 面向人（展示）。两者职责不同，所以保留双字段。

### lessons / scenes 引用制

Course 的 `lessons` 和 Lesson 的 `scenes` 都是 ID 列表，不内嵌完整实体。理由一致：避免课程树数据膨胀，支持按需加载。

### content 必填

Scene 的 `content` 指向内容资源的完整 URL，是必填字段。场景的核心载体是内容——没有内容的场景不构成场景，这是 Scene 与 Step 的本质区别。命名为 `content` 而非 `videoUrl`，是因为内容不一定是视频，也可能是其它可播放资源。

### choices 契约必填

Scene 的 `choices` 契约上始终存在（必填），类型为 `Choice[]`。空数组表示终结场景。必填的理由：空数组和「字段缺失」在语义上不同——空数组表示「没有分支」，字段缺失表示「契约不完整」。必填保证客户端解析逻辑统一。

### Step 只有两个字段

Step 只有 `order` 和 `description`，职责极其单一：描述「做什么」。验证方式由 Criterion 承载，分支逻辑由 Choice 承载。Step 不需要承担额外职责。`order` 从 1 开始而非 0，因为步骤序号面向学员展示，「第 0 步」在语义上不自然。

### Criterion 无 lessonId

Criterion 没有 `lessonId` 字段。课时级标准通过 API 路由（`GET /lessons/{lessonId}/criteria`）关联，不在实体层面建立硬链接。这保持了 Criterion 的独立性——它只关心「标准是什么」，不关心「属于哪个课时」。

### status 统一枚举

所有实体共享 `draft` / `published` 状态语义，为空时等同 `draft`。枚举为小写字符串，沿用 API 形态，不使用大写枚举值。统一状态语义简化了发布逻辑——一套状态机覆盖整个课程树。

### 三语言实现对照

| 维度 | Go | Python | Dart |
|------|-----|--------|------|
| 基础结构 | 结构体（`struct`） | Pydantic `BaseModel`（frozen） | 普通 `class` |
| 不可变性 | 无强制（结构体可变） | `frozen=True` 强制不可变 | `final` 字段 |
| JSON 标签 | `json:"fieldName"` | `Field(alias="fieldName")` | 手写 `fromJson` / `toJson` |
| 必填/可选 | 指针类型表可选 | `Optional[T]` + 默认值 | `T?` + 默认值 |
| 子实体 | 切片类型 | `list[T]` | `List<T>` |
| 序列化 | `encoding/json` 内建 | Pydantic 内建 | 手写 `fromJson` / `toJson` |

Go 包是唯一事实源——各语言 SDK 与服务端实现均与其对齐。三语言的 JSON 字段名完全一致（camelCase），确保 API 契约的跨语言一致性。

## 实体清单

| 实体 | 文件 | 聚合角色 | 职责 |
|------|------|---------|------|
| Course | [course.md](./course.md) | 聚合根 | 课程，教学单元 |
| Lesson | [lesson.md](./lesson.md) | 聚合内实体 | 课时，教学内容的最小组织单元 |
| Scene | [scene.md](./scene.md) | 聚合内实体 | 场景，课时的互动视频片段 |
| Criterion | [criterion.md](./criterion.md) | 聚合外引用 | 验收标准，跨领域对接的原子单元 |
| Step | [step.md](./step.md) | 值对象 | 步骤，场景内的操作步骤 |
| Choice | [choice.md](./choice.md) | 值对象 | 分支选项，场景内的跳转决策 |
