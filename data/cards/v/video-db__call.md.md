# video-db/call.md

⭐ 2,718 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/video-db/call.md) · [官网](https://docs.videodb.io/examples-and-tutorials/ai-copilots/call-md) · 组织维护

**会议录制与实时转写桌面应用，供 agent 循环调用**

Call.md 是一款 Electron 桌面应用，本地录制屏幕与双通道音频（麦克风+系统音频），经 VideoDB 实时转写区分发言者，并在通话中提供 Live Assist 建议、对话指标、coaching 提醒和 MCP 工具自动触发；会后生成三段式摘要（概述/要点/行动项）、Markdown 导出并推送 n8n/Zapier 等 webhook。录制上限 2 小时，数据存于本地 SQLite；转写与 AI 功能需联网并注册 VideoDB API key。官方安装包仅支持 macOS，Windows/Linux 需源码构建且录制受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双通道实时转写（你 vs 对方），由 VideoDB 提供
- 会中 AI Live Assist 建议与对话指标（语速/话轮占比/独白检测）
- MCP agent 从对话中检测信息需求并自动调用已连接工具
- 会后三段式 AI 摘要与 markdown 结构化导出、webhook 推送

## 适用场景

- 销售/客户通话中获取实时话术建议并追踪对话指标
- 会后自动生成含行动项的会议纪要并同步到日历/CRM
- 在 Claude/ChatGPT 中检索历史会议内容与决策片段
- 通过 n8n/Zapier 把会议数据接入自动化工作流

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L14:  Turn meetings into live agent loops. Record, transcribe, and analyze meetings with real-time AI intelligence — bef
> L82: Call.md turns meetings into live agent loops. It records locally, transcribes in real-time (you vs them), and provi
> L114: - **VideoDB Integration** - Transcription and AI features require internet connectivity

## 星数曲线

```mermaid
xychart-beta
    title "video-db/call.md 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 2036 --> 2780
    line [2098, 2100, 2101, 2257, 2490, 2647, 2676, 2683, 2691, 2695, 2699, 2701, 2704, 2708, 2707, 2710, 2713, 2715, 2713, 2715, 2716, 2718]
```

2026-11-17 2,098 → 2026-12-16 2,718（+620）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `275e24562163` · [字段定义](../../DATASET.md)*
