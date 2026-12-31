# fredigyn/jarvis-hibrido

⭐ 4 · HTML · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fredigyn/jarvis-hibrido) · [官网](https://www.youtube.com/watch?v=sjdz6Nztrhg) · 个人维护

**Windows 免费语音助手：浮动头像对话并操作电脑**

面向 Windows 桌面用户的免费开源语音助手，以 Electron 实现：浮动头像承载对话，Gemini Live 负责语音输入与合成，思考与执行由可选的'大脑'完成——内嵌浏览器打开 ChatGPT/Claude 免费网页账户（最多 5 个 Claude），或本地 OpenCode 运行 DeepSeek 模型；Desktop Commander 通过 MCP 在本机执行打开程序、整理文件、运行命令等操作。语音克隆（XTTS）与 Fish Audio/ElevenLabs 为可选项。无自建服务器，登录凭据存于本地浏览器分区，API 密钥经 Windows DPAPI 加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Live 语音交互 + 可切换的多个'大脑'（ChatGPT/Claude 网页账户/OpenCode+DeepSeek）
- Desktop Commander 经 MCP 在本机执行程序、文件与命令操作
- 语音克隆（XTTS，需 NVIDIA 显卡）与 Fish Audio/ElevenLabs 集成为可选
- API 密钥 DPAPI 加密、请求前过滤密码/token，无项目自建中间服务器

## 适用场景

- 在 Windows 上通过语音让 AI 代为操作电脑（开程序、整理文件、执行命令）
- 利用免费网页账户与本地模型搭建无付费 API 的个人助手
- 在桌面 HUD 面板查看系统状态、行情与任务结果

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: **Jarvis Híbrido** é um assistente de voz gratuito e aberto para Windows. Ele fica na sua área de trabalho como um *
> L71: - **Gemini Live** cuida do áudio: escuta o microfone e gera a fala. Ele não resolve a tarefa sozinho — só repassa o
> L73: - **Desktop Commander** é o braço no computador, conectado por MCP (Model Context Protocol). O Jarvis inicia o agen

## 星数曲线

```mermaid
xychart-beta
    title "fredigyn/jarvis-hibrido 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6a447cb692aa` · [字段定义](../../DATASET.md)*
