# 技术决策

本文件夹收录课程域开发过程中涉及的技术决策，按阶段组织。每个文档记录一个决策主题，包含决策背景、要点和相关代码位置。

决策索引来源于 [ROADMAP.md](../ROADMAP.md)，内容从仓库各处（toolkit、provider、规格文档）发掘整理。

## Go 专题

与 Go 语言直接相关的技术决策，详见 [go/](./go/) 目录。

| # | 主题 | 文件 |
|---|------|------|
| 5 | [字段命名的口径](./go/field-naming.md) | Go JSON 标签风格与跨语言转换层 |
| 6 | [单一事实源的位置](./go/single-source-of-truth.md) | Go struct 作为字段定义的权威来源 |
| 14 | [Go 子目录模块的发布陷阱](./go/go-submodule-publishing.md) | `go get` 解析失败的原因与修复 |

## 决策清单

### 第一阶段：模型从哪里来

| # | 主题 | 文件 |
|---|------|------|
| 1 | [课程树的层数](./course-tree-depth.md) | 课程树层级的选择与取舍 |
| 2 | [实体的父子挂接方式](./entity-parent-child.md) | 子实体引用父级的机制 |
| 3 | [验收标准是一等实体](./criterion-first-class.md) | Criterion 的独立地位与挂接方式 |
| 4 | [跨领域对齐的方式](./cross-domain-alignment.md) | 跨域引用的实现策略 |

### 第二阶段：契约定给谁看

| # | 主题 | 文件 |
|---|------|------|
| 5 | [字段命名的口径](./go/field-naming.md) | 跨语言 SDK 的 JSON 键风格选择 |
| 6 | [单一事实源的位置](./go/single-source-of-truth.md) | 字段定义的权威来源 |
| 7 | [API 路径也是契约](./api-routes-contract.md) | 路由模板的管理方式 |
| 8 | [状态枚举的书写形态](./state-enum.md) | 状态值的字面量与文档表述 |

### 第三阶段：客户端只认谁

| # | 主题 | 文件 |
|---|------|------|
| 9 | [客户端的最小依赖集](./client-minimal-deps.md) | Studio 构建时的 API 地址变量 |
| 10 | [上游聚合的边界](./upstream-aggregation.md) | 客户端不可见的三类上游调用 |
| 11 | [回写的安全设计](./writeback-security.md) | 伪造标准 ID 的拦截与重复提交处理 |
| 12 | [播放器数据组装的归属](./player-assembly.md) | 展示适配在内容源还是集成层 |

### 第四阶段：公共代码放哪里

| # | 主题 | 文件 |
|---|------|------|
| 13 | [工具箱的定位声明](./toolkit-positioning.md) | 新建共通代码仓库前的必要声明 |
| 14 | [Go 子目录模块的发布陷阱](./go/go-submodule-publishing.md) | `go get` 解析失败的原因与修复 |
| 15 | [版本号的上游依据](./version-source-of-truth.md) | 语言包正式版的判定标准 |
| 16 | [测试的三层分工](./testing-strategy.md) | 单元、契约、端到端的分层与共享标本 |

### 第五阶段：文档跟着谁走

| # | 主题 | 文件 |
|---|------|------|
| 17 | [规格文档的重写原则](./spec-rewrite.md) | 规格与库定义不一致时的收敛方向 |
| 18 | [仓库级 CHANGELOG 的收窄](./changelog-scope.md) | scope 版本信息的迁移与 CHANGELOG 粒度 |
