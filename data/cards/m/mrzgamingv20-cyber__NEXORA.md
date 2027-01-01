# mrzgamingv20-cyber/NEXORA

⭐ 3 · Kotlin · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/mrzgamingv20-cyber/NEXORA) · 个人维护

**自带 API key 的 Android AI 聊天客户端，无后端无遥测**

Kotlin + WebView 架构的 Android 聊天应用：消息从手机直连所选服务商，历史存于本地 Room 数据库，密钥保存在 EncryptedSharedPreferences 并由 Android Keystore 加固。支持流式输出、Markdown/代码块、Regenerate 与编辑重发；插件为纯文本模板的 slash 命令，不执行代码。提供三种登录方式（Google 走 AI Studio 获取免费 Gemini key、OpenRouter OAuth/PKCE、粘贴 API key）。构建需 JDK 17 与 Android SDK platform 35，可从 Releases 下载 APK 或自行编译。已知限制包括无上下文裁剪、无图片/语音输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器、OpenRouter、Anthropic、Gemini 四类服务商接入
- 密钥以 AES-256-GCM 存于 EncryptedSharedPreferences，web 层不可回读
- 插件为数据而非代码，内置 /translate、/summarize、/read 等命令
- 本地历史支持导出 JSON，无后端无遥测

## 适用场景

- 在手机上用自己的 API key 与多家模型服务商对话
- 连接本机 Ollama/LM Studio 等本地服务器使用
- 需要聊天记录仅存本地并可导出的隐私场景

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3:  A small Android chat client for AI models, with your own API key .
> L18: Nexora sends your messages straight from the phone to the provider you choose and

## 星数曲线

```mermaid
xychart-beta
    title "mrzgamingv20-cyber/NEXORA 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `39624624fda9` · [字段定义](../../DATASET.md)*
