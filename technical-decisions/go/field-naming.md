# 字段命名的口径

> 决策阶段：第二阶段 — 契约定给谁看

## 决策问题

各语言 SDK 的 JSON 键选了什么风格？哪一个生态需要转换层、转换发生在包内哪条边界？

## 决策要点

### 统一 camelCase

所有字段名采用服务端 API 的 `camelCase` 风格（如 `courseId`、`sortOrder`、`targetSceneId`）。Go 和 Dart 直接使用 camelCase，无需转换。

### Python 的转换层

Python 生态遵循 PEP 8 的 `snake_case` 约定。转换发生在 Pydantic 模型的序列化边界：Python 内部使用 `snake_case`，通过 `Field(alias="camelCase")` 在序列化/反序列化时桥接。

### 转换边界

转换只发生在包内一个位置：Pydantic `BaseModel` 的字段定义处。包的对外接口（JSON 输入/输出）保持 camelCase，与 API 契约一致。

### 选择理由

camelCase 是 API 契约的统一语言。Python 侧的转换是语言生态的适配成本，不扩散到其他语言或 API 层。

## 相关代码

- Python SDK 中 Pydantic 模型的 `Field(alias=...)` 定义
- Go / Dart 模型中的 `json:"fieldName"` 标签

## 复盘提示

- Python 侧的 alias 是在哪个版本引入的？
- 有没有字段在转换过程中出现过命名冲突？
