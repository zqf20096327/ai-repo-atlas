# Koishi007/koishi-ai-pet

⭐ 31 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Koishi007/koishi-ai-pet) · 个人维护 · 中文 README

**以古明地恋为形象的 LLM 桌面 AI 虚拟宠物**

基于 PySide6 的桌面 AI 桌宠，形象为东方Project的古明地恋。LLM 通过 API 或本机 Ollama 驱动其自主行动、屏幕截图感知、窗口物理交互与主动对话；内置 SQLite 持久记忆、宠物状态参数、网页搜索/终端/文件操作/B站等工具系统，可接入外部 MCP server，命令执行按策略弹确认。支持 local 离线模式（不调 LLM）与首选/备选模型自动切换。Windows/macOS/Linux 提供一键安装脚本，语音输入需配置讯飞 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截图分析 + 窗口探测的屏幕视觉感知
- SQLite 持久记忆与向量/关键词检索，带可视化记忆管理窗口
- 工具系统：网页搜索、无头浏览器、终端、文件操作、RAG 知识库、B站互动等
- 接入外部 MCP server（stdio 与 streamable HTTP），调用前按风险确认

## 适用场景

- 在桌面上养一只可对话、有记忆的 AI 桌宠
- 让宠物感知屏幕内容并协助搜索、待办、天气查询
- 接入自有 OpenAI 兼容 API 或本地 Ollama 驱动交互

## 场景标签

`AI 助手` `聊天机器人` `Agent 记忆` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L6: > 基于 PySide6 + LLM 的桌面 AI 虚拟宠物，形象来自东方Project的古明地恋，能感知屏幕、与窗口互动、与用户对话。
> L71: |`api`|调用 LLM，按「首选通道」连接（`LLM_PROVIDER`：OpenAI 兼容接口或 Google Gemini）|正常使用，选购第三方 API（Mimo、硅基流动、DeepSeek 等）或使用 Gemini|

## 星数曲线

```mermaid
xychart-beta
    title "Koishi007/koishi-ai-pet 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-12-04 31 → 2027-01-02 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `1c34f0d9aebb` · [字段定义](../../DATASET.md)*
