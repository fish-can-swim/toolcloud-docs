# JWT 在线解析与生成工具

> 在线地址：[https://toolcloud.top/jwt.html](https://toolcloud.top/jwt.html)

一个功能完整的 JWT（JSON Web Token）调试工具，支持 HS256 签名验证、Header 和 Payload 可视化编辑，完全在浏览器本地运行。

---

## ✨ 主要功能

| 功能 | 说明 |
| :--- | :--- |
| **JWT 解析** | 将三段式 JWT 字符串分解为 Header、Payload、Signature，并自动解码 Base64Url 内容 |
| **签名验证** | 使用 HS256 算法和密钥验证 JWT 签名是否有效 |
| **生成 JWT** | 编辑 Header 和 Payload JSON，输入密钥，生成新的 JWT |
| **实时格式校验** | 检测 JWT 结构是否正确，提示错误位置 |

---

## 📖 使用场景

### 1. 调试后端返回的 Token
从 API 响应中拿到 JWT，粘贴到工具中查看 Header 和 Payload 的内容，确认 `exp`、`iat` 等字段是否符合预期。

### 2. 验证签名有效性
怀疑 Token 被篡改？输入密钥，工具会告诉你签名是否匹配。

### 3. 生成测试用的 JWT
开发阶段需要模拟一个有效 Token，可以直接编辑 Payload JSON，填写密钥，一键生成 JWT。

### 4. 学习 JWT 结构
初学者可以通过本工具直观地看到 JWT 三部分的构成，理解 Base64Url 编码和签名的作用。

---

## 🧠 常见问题（FAQ）

### Q1: 支持哪些签名算法？
目前支持 **HS256**（HMAC-SHA256），这是对称加密算法，需要密钥。后续可能增加 RS256 等非对称算法。

### Q2: 密钥是什么？从哪里获得？
密钥（secret）是用于生成和验证签名的字符串。服务端在签发 JWT 时使用同一个密钥。你需要在调试时从服务端拿到正确的密钥。

### Q3: 为什么我的 JWT 解析出来 Header/Payload 是乱码？
JWT 的 Header 和 Payload 部分是 Base64Url 编码的 JSON。本工具会自动解码，乱码通常是因为 JWT 格式错误（例如缺少点号，或者包含了非 Base64Url 字符）。

### Q4: 签名验证失败可能的原因？
1. 密钥不正确
2. JWT 被篡改（Header 或 Payload 内容变化）
3. 签名算法不匹配（本工具仅支持 HS256）

### Q5: 我看到的 Payload 里有 `exp`、`iat` 等字段是什么意思？
- `exp`：过期时间（Expiration Time），Unix 时间戳
- `iat`：签发时间（Issued At）
- `nbf`：生效时间（Not Before）
- `sub`：主题（Subject）
- `aud`：受众（Audience）

这些是 JWT 标准注册声明，但不是必须的。工具不会自动验证这些时间字段，只是展示内容。

---

## 🔗 与其他工具的对比

| 工具 | HS256 验证 | 编辑 Payload 生成 JWT | 本地运行 | 免费 |
| :--- | :---: | :---: | :---: | :---: |
| **ToolCloud JWT 工具** | ✅ | ✅ | ✅ | ✅ |
| jwt.io | ✅ | ✅ | ❌（依赖网络） | ✅ |
| 其他在线工具 | 部分支持 | 部分支持 | ❌ | 有广告 |

> 注：jwt.io 是官方推荐的在线工具，但需要加载远程字体和脚本，且代码不开源。本工具完全自包含，无外部依赖。

---

## 🛠️ 技术实现说明

- 使用 `js-base64` 库（可选）或原生 `atob` / `btoa` 处理 Base64Url
- 通过 `crypto.subtle`（Web Crypto API）进行 HMAC-SHA256 签名，确保安全性
- 纯前端，密钥和 JWT 不会离开你的浏览器

---

## 📢 反馈与建议

如需增加 RS256 / ES256 等非对称算法支持，欢迎反馈。

- GitHub Issues：[toolcloud-docs/issues](https://github.com/你的用户名/toolcloud-docs/issues)

---

**立即使用**：[https://toolcloud.top/jwt.html](https://toolcloud.top/jwt.html)

*最后更新：2026-05-20*