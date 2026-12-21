# isair/jarvis

⭐ 2,506 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/isair/jarvis) · [官网](https://barissencan.com/jarvis/) · 个人维护

**本地运行的桌面语音 AI 助手，保护隐私**

一款本地优先的桌面 AI 助手，以语音为主、支持文字聊天，可在 macOS、Windows 与 Linux 运行。语音识别、语言模型与语音合成均在本机硬件上执行，日记与知识图谱保存在本地，敏感信息在进入模型上下文前脱敏。支持呼名唤醒加入正在进行的对话、跨会话个人记忆、MCP 工具接入、按热键向其他应用听写粘贴文本。安装通过 GitHub Releases 下载安装包，设置向导引导选择 Ollama 或 OpenAI 兼容本地模型服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音识别、语言模型与语音合成本地运行，日记与知识图谱保存在本机
- 支持接入无限 MCP 工具，并按请求选择性纳入相关工具上下文
- 本地日记与知识图谱跨会话记忆，可在 Memory Viewer 浏览
- 热键听写，本地转录后粘贴到其他应用，支持自定义词典

## 适用场景

- 在桌面通过语音与本地模型对话完成搜索、天气、截图 OCR 等任务
- 接入 Home Assistant 等通过 MCP 管理智能家居
- 按热键向任意应用本地语音听写输入
- 记录并回询过往对话、偏好与计划的个人记忆

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A private, local-first AI assistant with voice and text chat.
> L16: Address Jarvis by name anywhere in a sentence and follow up naturally. If Jarvis misses a short reply, say its name
> L37: **2. Choose your local models.** The setup wizard guides you through speech recognition and a model server. Use Oll

## 星数曲线

```mermaid
xychart-beta
    title "isair/jarvis 星数(近 23 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2383 --> 2517
    line [2394, 2397, 2405, 2424, 2433, 2440, 2443, 2449, 2454, 2459, 2461, 2467, 2472, 2478, 2489, 2491, 2493, 2495, 2496, 2500, 2503, 2505, 2506]
```

2026-11-22 2,394 → 2026-12-21 2,506（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `dc4c28216bdf` · [字段定义](../../DATASET.md)*
