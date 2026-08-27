# 产品决策

基于 ROADMAP 推断的产品级决策——**产品做什么、不做什么、为什么这样做**。与 `modeling-decisions/`（数据模型取舍）和 `technical-decisions/`（技术实现取舍）互补，构成完整的决策档案。

## 阅读指引

每个文档包含：决策背景、选择了什么、放弃了什么、为什么这样选。决策有先后，但不强制线性阅读。

## 决策清单

| # | 决策主题 | 关联阶段 | 文件 |
|---|---------|---------|------|
| 1 | [课程树精简：六级改三级](./course-tree-levels.md) | 验证期 | `course-tree-levels.md` |
| 2 | [双场景并存：Student 与 University](./dual-scenario.md) | 验证期 | `dual-scenario.md` |
| 3 | [Studio 的定位：视图切换器而非编辑器](./studio-as-view-switcher.md) | 验证期 | `studio-as-view-switcher.md` |
| 4 | [AI 退居幕后：非实时分析而非实时生成](./ai-offline-analysis.md) | 验证期 | `ai-offline-analysis.md` |
| 5 | [CLI 先行的工程路径](./cli-first-engineering.md) | 验证期 | `cli-first-engineering.md` |
| 6 | [考核模型：评分模式切换](./grading-mode-switch.md) | 验证期 | `grading-mode-switch.md` |
| 7 | [课程生产工厂化：从人治到法治](./factory-production.md) | 正式期 | `factory-production.md` |
| 8 | [内容生产双轨：先写后录与先教后补](./dual-content-pipeline.md) | 验证期 | `dual-content-pipeline.md` |
| 9 | [底层隔离与 UI 层组装](./separation-of-layers.md) | 验证期 | `separation-of-layers.md` |
| 10 | [蓝图互通：CLI 与 Studio 的数据交换](./blueprint-interop.md) | 验证期 | `blueprint-interop.md` |
| 11 | [发布安全设计：状态机与保护规则](./release-safety.md) | 验证期 | `release-safety.md` |
| 12 | [数据飞轮：离线分析驱动决策树生长](./data-flywheel.md) | 正式期 | `data-flywheel.md` |

## 与 ROADMAP 的对应关系

| ROADMAP 阶段 | 核心问题 | 涉及的产品决策 |
|-------------|---------|---------------|
| 验证期（0.x.y） | 这个结构能否支撑持续产出？ | #1, #2, #3, #4, #5, #6, #8, #9, #10, #11 |
| 正式期（x.y.z） | 如何让知识库成为可信赖的知识来源？ | #7, #12 |
