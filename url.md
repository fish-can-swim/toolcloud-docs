# URL 编码 / 解码工具

> 在线地址：[https://toolcloud.top/url.html](https://toolcloud.top/url.html)

一个简单、可靠的 URL 编码解码工具，完全基于浏览器原生 API，支持 `encodeURIComponent` 及其对应的解码操作。

---

## ✨ 主要功能

| 功能 | 说明 |
| :--- | :--- |
| **URL 编码** | 将字符串中的特殊字符（如 `&`, `=`, `?`, 中文等）转换为 `%XX` 格式 |
| **URL 解码** | 将编码后的字符串还原为原始内容 |
| **一键复制** | 点击按钮即可复制编码/解码后的结果 |
| **实时同步** | 输入内容后自动等待防抖，也可手动点击转换 |

---

## 📖 使用场景

### 1. 构造 GET 请求参数
需要将用户输入的中文或特殊符号放入 URL 查询参数时，先编码再拼接。

### 2. 解析浏览器地址栏参数
从 `location.search` 拿到类似 `%E4%B8%AD%E6%96%87` 的字符串，解码后即可显示原文。

### 3. 处理 Cookie 值
Cookie 值中如果包含分号、空格等特殊字符，需要编码存储，读取时解码。

### 4. 前端表单数据提交
使用 `application/x-www-form-urlencoded` 格式提交表单时，浏览器会自动编码，本工具可用于调试。

---

## 🧠 常见问题（FAQ）

### Q1: `encodeURIComponent` 和 `encodeURI` 有什么区别？
- **encodeURIComponent**：会编码除了 `A-Z a-z 0-9 - _ . ! ~ * ' ( )` 之外的所有字符，**适合编码 URL 参数值**。
- **encodeURI**：不会编码 `;/?:@&=+$,#` 这些保留字符，适合编码整个 URL 路径。

本工具使用的是 `encodeURIComponent` / `decodeURIComponent`，这是最常用的参数编码方式。

### Q2: 为什么中文会变成 `%E4%B8%AD%E6%96%87`？
这是 UTF-8 编码的 URL 编码形式。每个中文字符在 UTF-8 中占 3 个字节，对应三个 `%XX`。

### Q3: 解码时提示“URI malformed”？
说明输入的字符串不是合法的 URL 编码格式，例如包含孤立的 `%` 或者无效的十六进制序列。请检查原始数据是否正确。

### Q4: 这个工具会把空格转成 `%20` 还是 `+`？
- `encodeURIComponent` 将空格编码为 `%20`
- `application/x-www-form-urlencoded` 传统格式使用 `+` 表示空格

如果需要 `+` 形式的空格，本工具暂不直接支持，但你可以先编码再将 `%20` 替换为 `+`。

### Q5: 能处理 emoji 吗？
可以。Emoji（如 😀）会被正确编码为类似 `%F0%9F%98%80` 的格式，解码后恢复原样。

---

## 🔗 与其他工具的对比

| 工具 | 支持 encodeURIComponent | 一键复制 | 本地运行 | 免费 |
| :--- | :---: | :---: | :---: | :---: |
| **ToolCloud URL 工具** | ✅ | ✅ | ✅ | ✅ |
| 在线工具网站 A | ✅ | ❌ | ❌ | 有广告 |
| 在线工具网站 B | ❌（仅encodeURI） | ✅ | ❌ | 有广告 |

---

## 🛠️ 技术实现说明

- 使用 `encodeURIComponent` 和 `decodeURIComponent` 原生 API
- 防抖处理避免频繁转换
- 纯前端，数据不上传

---

## 📢 反馈与建议

如需增加 `encodeURI` 模式或支持 `+` 空格，欢迎反馈。

- GitHub Issues：[toolcloud-docs/issues](https://github.com/你的用户名/toolcloud-docs/issues)

---

**立即使用**：[https://toolcloud.top/url.html](https://toolcloud.top/url.html)

*最后更新：2026-05-20*