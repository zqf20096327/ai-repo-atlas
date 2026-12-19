# GetSteno/Steno

⭐ 12 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/GetSteno/Steno) · [官网](https://getsteno.app) · 组织维护

**在 Mac/Linux 本地转录会议并用你的 AI 代理写纪要的助手**

运行于 macOS（Debian/Ubuntu）桌面的会议助手：手动启动监听后本地完成通话（Teams/Zoom/Meet 等）与线下会议的实时转录、说话人区分、会末高精度重转录，并生成含决定、行动项的纪要。摘要与语音问答通过用户已有的 AI 代理 CLI（Claude Code、Codex、Gemini CLI 等）或可选的本地模型完成，文本经由用户订阅发送，音频与转录始终留在本机，数据存于本地 SQLite，无服务器与遥测。支持录音文件导入、语音指令、项目分组、会议准备与多种输出格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 音频采集与转录全程在本机完成，数据存本地 SQLite，无服务器与遥测
- 复用用户已有的 AI 代理（Claude Code/Codex/Gemini CLI 等）或本地模型生成摘要，本地模型仅写摘要
- 实时转录区分本人麦克风与通话音频，支持词汇修正与噪声幻觉句过滤
- 语音指令搜索代码/Jira/Confluence/Datadog，代理只读访问

## 适用场景

- 在线上或线下会议后自动得到带行动项的会议纪要
- 本地导入录音/视频文件做离线转录
- 不联网的会议场景用本地模型写摘要
- 会议中语音提问并检索代码库与工单系统

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: **A meeting assistant that runs on your Mac or Linux computer (Debian, Ubuntu).** Sténo
> L9: CLI, OpenCode…), with your own subscription, or a local model that works offline. Audio and
> L86: - **Local AI for the summaries** (optional, supported in 1.0; the measurements are in

## 星数曲线

```mermaid
xychart-beta
    title "GetSteno/Steno 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-14 11 → 2026-12-19 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `95e67d8d0ede` · [字段定义](../../DATASET.md)*
