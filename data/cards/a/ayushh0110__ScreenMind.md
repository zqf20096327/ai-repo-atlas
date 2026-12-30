# ayushh0110/ScreenMind

⭐ 254 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ayushh0110/ScreenMind) · [官网](https://screenmind.space/) · 个人维护

**本地屏幕录制记忆应用：截图分析、语音转录，可搜索可对话**

本地运行的屏幕记忆应用：按内容变化检测截图，用 Gemma 4 多模态模型分析应用、活动类别与场景布局；语音备忘与会议音频由 Gemma 4 原生音频编码器转录，生成结构化摘要。提供混合搜索（MiniLM 语义嵌入 + FTS5 关键词）与对话式 RAG。通过 llama-server 运行本地模型，应用内 Model Hub 下载模型与量化变体，无需终端。包含敏感信息自动脱敏、AES 加密、PIN 锁与数据保留策略；面向注重隐私的个人用户与开发者。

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

- Gemma 4 单模型承担视觉分析、音频转录与推理，无需 Whisper
- 应用内 Model Hub 下载并切换模型量化变体（Q4_0/Q8_0/BF16 等）
- 敏感数据自动脱敏、AES 加密存储、数据保留自动删除
- MCP Server 将屏幕历史暴露给 Claude Desktop、Cursor、VS Code

## 适用场景

- 回顾并搜索我看过/做过什么，按语义查找屏幕历史内容
- 会议自动转录并生成结构化摘要
- 通过 MCP 在 Cursor/Claude Desktop 中查询我的屏幕记忆
- 不联网地记录并分析日常工作以保护隐私

## 场景标签

`RAG` `语音识别` `多模态` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: **Captures your screen → Analyzes with Gemma 4 → Builds a searchable AI memory**
> L39: - **💬 Chat with Memory** — Conversational RAG with follow-up support. Ask "what did Alex say on Discord?" → get the
> L181: pip install screenmind

## 星数曲线

```mermaid
xychart-beta
    title "ayushh0110/ScreenMind 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-30"]
    y-axis "stars" 249 --> 255
    line [250, 251, 250, 251, 250, 251, 253, 254, 254]
```

2026-12-01 250 → 2026-12-30 254（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `959e20e84b60` · [字段定义](../../DATASET.md)*
