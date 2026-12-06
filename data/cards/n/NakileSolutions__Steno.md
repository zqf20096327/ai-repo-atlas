# NakileSolutions/Steno

⭐ 11 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/NakileSolutions/Steno) · [官网](https://getsteno.app) · 组织维护

**Mac/Linux 本地会议助手：转录会议并生成纪要**

运行在 Mac 与 Linux 上的会议助手：本地转录视频会议（Teams、Zoom、Meet 等）与面对面会议，生成包含决策与行动项的纪要，支持语音提问并检索代码仓库、Jira、Confluence、Datadog 等数据源。摘要与问答通过用户已有的 agent CLI（订阅自付）或可选的本地模型完成，音频与转录数据保留在本机，数据存于 SQLite，无服务器与遥测。以 Tauri/Rust 桌面应用形式分发，提供命令行导入导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地实时转录，会议结束时用更准确的模型重新转录并区分说话人
- 摘要通过用户已有 agent CLI 或可选本地模型生成，本地模式可离线运行
- 语音命令问答，agent 以只读方式检查项目待办并给出证据
- 导出 Markdown/PDF/字幕格式，支持 .steno 加密分享文件

## 适用场景

- 会议结束后自动生成决策与行动项纪要
- 保密会议全程本地处理，音频不出电脑
- 口头向 AI 提问并让它检索 Jira/代码库回答

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: **A meeting assistant that runs on your Mac or Linux computer (Debian, Ubuntu).** Sténo
> L6: transcribes your calls (Teams, Slack, Zoom, Webex, Discord, FaceTime, Google Meet…) and your
> L9: CLI, OpenCode…), with your own subscription, or a local model that works offline. Audio and
> L59: - **Local AI for the summaries** (optional, **experimental**: summary quality is not measured

## 星数曲线

```mermaid
xychart-beta
    title "NakileSolutions/Steno 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-04 10 → 2026-12-06 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1edbf59f5027` · [字段定义](../../DATASET.md)*
