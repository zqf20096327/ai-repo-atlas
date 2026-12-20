# ayushh0110/ScreenMind

⭐ 253 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ayushh0110/ScreenMind) · [官网](https://screenmind.space/) · 个人维护

**本地屏幕记忆工具：截图分析+可搜索对话**

持续捕获屏幕截图并用本地多模态模型（Gemma 4，经 llama-server 运行）分析内容，构建可搜索的屏幕历史记忆；支持内容变化触发的智能捕获、语义+关键词混合搜索、对话式 RAG 问答、语音备忘录与会议转录、每日摘要及 Markdown/Python 自动化 Agent。数据全部本地处理，提供 AES 加密、敏感信息自动脱敏、PIN 锁与保留期清理。经 pip 安装，支持 Windows/macOS/Linux，要求 Python 3.10+，推荐 4GB+ VRAM GPU（可纯 CPU）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截图经 Gemma 4 视觉分析生成结构化 JSON（应用、活动类别、场景描述、布局区域）
- 混合搜索：MiniLM 语义嵌入 + FTS5 关键词，支持对话式 RAG 追问
- 语音备忘录与会议转录由 Gemma 4 音频编码器本地完成
- MCP Server 暴露屏幕历史给 Claude Desktop/Cursor/VS Code，Obsidian/Notion 同步

## 适用场景

- 回顾并搜索我过去看过的屏幕内容
- 对会议录音生成结构化摘要
- 在本地构建基于屏幕历史的自动化 Agent

## 场景标签

`RAG` `多模态` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L3: **Captures your screen → Analyzes with Gemma 4 → Builds a searchable AI memory**
> L39: - **💬 Chat with Memory** — Conversational RAG with follow-up support. Ask "what did Alex say on Discord?" → get the
> L58: - **100% Local** — All data stays on your machine. No telemetry. Ever. The network is only used to download llama-s

## 星数曲线

```mermaid
xychart-beta
    title "ayushh0110/ScreenMind 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 248 --> 254
    line [249, 250, 251, 250, 251, 250, 251, 253, 253]
```

2026-11-21 249 → 2026-12-20 253（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `26e81675f29d` · [字段定义](../../DATASET.md)*
