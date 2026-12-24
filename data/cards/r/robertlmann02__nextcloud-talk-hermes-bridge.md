# robertlmann02/nextcloud-talk-hermes-bridge

⭐ 20 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/robertlmann02/nextcloud-talk-hermes-bridge) · 个人维护

**把 Hermes Agent 助手接入 Nextcloud Talk 的自托管桥接器**

独立集成项目，通过 Talk bot webhook 将 Hermes Agent 接入 Nextcloud Talk，使个人、团队与自托管用户在聊天中向 AI 助手提问并获得回复。机制包括：按房间排序的后台任务队列与进度通知、用户/房间/配置/工具四级权限与受保护操作交互审批、可选 SQLite 本地记忆实现跨会话上下文、ffmpeg+whisper.cpp 语音转录、Poppler 处理 PDF、定时通知与可选 cron 插件。默认路径为 CLI 桥接，原生 Gateway 集成为实验性且仅支持文本。需单独配置的 Hermes 安装与 HTTPS 路由。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Talk bot webhook 接入，带队列任务、进度通知与 /jobs 检查命令
- 用户/房间/配置/工具权限体系与受保护操作的认证审批流程
- 可选本地 SQLite 记忆与最近会话上下文组合实现跨会话连续性
- 语音消息经 ffmpeg 与 whisper.cpp 转录，PDF 经 Poppler 提取文本

## 适用场景

- 在自己托管的 Nextcloud Talk 房间里与 AI 助手对话并追问
- 在聊天中提交文档总结、报告撰写等长任务并跟踪进度
- 对受保护工具操作要求逐条审批的自托管团队环境
- 用语音消息向助手下达请求

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: **Intelligent AI assistance within Nextcloud Talk.**
> L46: The standard CLI-backed bridge is the default. Optional features require the dependencies and permissions in Config
> L89: - A separately configured Hermes installation with the selected model/provider and supported transport. The default

## 星数曲线

```mermaid
xychart-beta
    title "robertlmann02/nextcloud-talk-hermes-bridge 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-13 19 → 2026-12-24 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b8512e7dc50c` · [字段定义](../../DATASET.md)*
