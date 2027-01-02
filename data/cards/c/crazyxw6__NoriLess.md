# crazyxw6/NoriLess

⭐ 11 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/crazyxw6/NoriLess) · [官网](https://noriless.thevibehosting.com/) · 个人维护 · 中文 README

**BYOK 用户的本地多模型聊天客户端，带隐私脱敏**

面向自带 API Key（BYOK）用户的本地 AI 聊天客户端，MIT 开源，主打纯聊天与隐私安全。关键机制：发送前对 API Key、手机号、身份证、银行卡等敏感信息做本地可逆脱敏并生成 diff 对照记录；API Key 经 WebCrypto AES-GCM 256 加密存储于本机，数据全部留在浏览器 localStorage/IndexedDB，零数据上报。生产包约 2.5 MB，提供 Windows 桌面版（Tauri）、在线网页版与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容、Claude、Gemini 三协议原生直连
- 本地可逆 PII 脱敏 + 仿形假密钥 + 左右对照 diff 记录
- WebCrypto AES-GCM 256 密钥库，对话与密钥仅存本机
- 内置本地代理：读取系统代理，支持 HTTP/HTTPS/SOCKS5 与绕过规则

## 适用场景

- 在本地用多个厂商的 API Key 统一聊天，不经第三方中转
- 发送对话前自动遮蔽密钥、手机号等敏感信息
- 审查脱敏前后实际发往厂商的请求差异

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L27: **NoriLess**（*Nori* 如海苔般轻薄纯净，*Less* 取意少即是多）是一款专为自带 API Key（BYOK）用户打造的**轻盈、安静、隐私优先**的本地多模型 AI 聊天客户端。
> L61: - **三协议原生支持**：OpenAI 兼容格式（DeepSeek、硅基流动、OpenRouter、OpenAI、Ollama 及自定义中转）、Anthropic Claude 原生协议、Google Gemini 原生协议
> L66: - 自动识别并遮蔽：**API Key、私钥、数据库连接串、JWT、Bearer 令牌、UUID、手机号、邮箱、身份证（校验位）、银行卡（Luhn）、统一社会信用代码（GB 32100）、IPv4/IPv6/MAC、实体地址**，

## 星数曲线

```mermaid
xychart-beta
    title "crazyxw6/NoriLess 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 4, 11, 11]
```

2026-12-30 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `dea4c7a10e2a` · [字段定义](../../DATASET.md)*
