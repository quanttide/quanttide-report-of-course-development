# 单一事实源的位置

> 决策阶段：第二阶段 — 契约定给谁看

## 决策问题

判断一个字段该不该改，最终以哪个目录里的 Go 文件为准？服务端和 SDK 谁复制谁？

## 决策要点

### Go 包是唯一事实源

`packages/default/`（course-toolkit）中的 Go struct 定义是所有字段的权威来源。服务端实现和各语言 SDK 均与其对齐。

### 变更流程

修改字段 → 先改 toolkit Go 定义 → 服务端和 SDK 各自跟进 → 各自验证与 toolkit 的一致性。

### 为什么是 Go

- Go struct 的 `json` 标签直接定义了 API 契约（camelCase JSON 键）
- Go 是服务端语言，struct 定义与数据库 schema 和 API 响应直接对应
- 其他语言（Python、Dart）的模型定义是 Go 的镜像，而非独立定义

### 不是复制，是镜像

各语言 SDK 不是"复制"Go 定义，而是"镜像"其语义。实现策略因语言特性而异（Go 用 struct、Python 用 Pydantic、Dart 用手写序列化），但字段名、类型、语义保持一致。

## 相关代码

- `packages/default/` 中的 Go struct 定义
- 服务端对 toolkit 的导入和使用
- Python / Dart SDK 的模型定义

## 复盘提示

- 有没有出现过 Go 定义与 SDK 不一致的情况？如何发现和修复的？
- 如果未来引入新的语言 SDK，如何确保其与事实源对齐？
