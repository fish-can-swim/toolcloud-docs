# JSON 转 Go 结构体工具

> 在线地址：[https://toolcloud.top/go.html](https://toolcloud.top/go.html)

一个将 JSON 自动转换为 Go 语言结构体（struct）定义的工具，支持嵌套对象、数组、基本类型推断，生成的代码可直接复制到你的 Go 项目中。

---

## ✨ 主要功能

| 功能 | 说明 |
| :--- | :--- |
| **JSON → Go struct** | 输入合法的 JSON，一键生成对应的 Go 结构体定义 |
| **支持嵌套** | 自动处理嵌套对象，生成内嵌结构体 |
| **数组类型推断** | 根据数组元素类型生成 `[]Type` 字段 |
| **字段命名** | 自动将 JSON key 转换为导出字段名（首字母大写） |
| **JSON 标签** | 自动添加 `json:"key"` 标签 |
| **语法检查** | 实时验证 JSON 合法性，错误时提示位置 |

---

## 📖 使用场景

### 1. 根据 API 响应快速生成请求/响应结构体
复制 API 返回的 JSON 示例，粘贴到工具中，立即得到完整的 Go struct，节省手写时间。

### 2. 为配置文件定义结构体
项目中有 JSON 配置文件，使用本工具生成对应的结构体，方便代码中解析。

### 3. 学习 Go 结构体标签
新手可以通过生成的代码学习 `json` 标签的用法。

---

## 🧠 常见问题（FAQ）

### Q1: 生成的结构体是否包含 `omitempty` 选项？
默认不添加。如果你希望字段可选，可以手动添加 `omitempty`。后续版本可能会增加选项。

### Q2: 如何处理 JSON 中的 `null` 值？
如果 JSON 中某个字段值为 `null`，工具会推断其类型为 interface{} 或指针。建议手动调整为你预期的类型（例如 `*string` 或 `sql.NullString`）。

### Q3: 支持自定义时间格式吗？
目前时间字段会被推断为 `string` 类型。你可以手动将字段类型改为 `time.Time`，并实现自定义解析逻辑。

### Q4: 如果 JSON 的 key 包含特殊字符（如 `@`）怎么办？
Go 结构体字段名不能包含 `@` 等特殊字符。工具会将其转换为合法标识符（例如 `@timestamp` → `Timestamp`），但建议调整 JSON key 或使用 `json` 标签手动映射。

### Q5: 能否生成带有 `form` 或 `binding` 标签的结构体（用于 Gin 框架）？
目前仅生成 `json` 标签。如果你有常见框架的需求，欢迎反馈。

---

## 🔗 与其他工具的对比

| 工具 | 支持嵌套 | 数组推断 | JSON 标签 | 本地运行 | 免费 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **ToolCloud JSON→Go** | ✅ | ✅ | ✅ | ✅ | ✅ |
| json-to-go (线上) | ✅ | ✅ | ✅ | ❌ | ✅ |
| 其他在线转换 | 部分支持 | 部分支持 | 部分支持 | ❌ | 有广告 |

> json-to-go 是知名的在线工具，但依赖外部服务器，数据会上传。本工具完全本地运行，保护隐私。

---

## 🛠️ 技术实现说明

- 使用 `JSON.parse` 解析输入
- 递归遍历 JSON 树，推断 Go 类型规则：
  - `null` → `interface{}`
  - `boolean` → `bool`
  - `number` → `float64`（或可配置 int64？目前统一 float64）
  - `string` → `string`
  - `array` → `[]Type`，Type 由第一个非 null 元素决定
  - `object` → 生成嵌套 struct
- 字段名转换：首字母大写，移除特殊字符
- 输出格式化：使用 `go fmt` 风格缩进

---

## 📢 反馈与建议

如果你需要支持 `int` 而非 `float64`，或希望生成 `xml`/`yaml` 标签，请告知。

- GitHub Issues：[toolcloud-docs/issues](https://github.com/你的用户名/toolcloud-docs/issues)

---

**立即使用**：[https://toolcloud.top/go.html](https://toolcloud.top/go.html)

*最后更新：2026-05-20*