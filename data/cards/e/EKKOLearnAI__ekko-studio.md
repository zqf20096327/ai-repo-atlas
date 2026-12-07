# EKKOLearnAI/ekko-studio

⭐ 11,864 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/EKKOLearnAI/ekko-studio) · [官网](https://ekkostudio.xyz) · 组织维护 · 中文 README

**本地优先的多 agent 聊天、编码与可视化工作台**

在本地机器上运行 Ekko Agent、Hermes Agent、Claude Code、Codex 等 agent 的 Studio 工作区，提供单聊、群聊与可视化工作流三种组织方式，覆盖会话持久化、平台频道接入（Telegram/Discord/Slack 等 10 个平台）、模型与 provider 管理、多 profile、文件浏览器、看板、定时任务与用量统计。桌面版支持 Windows/macOS/Linux，可用 npm 或 Docker 自托管，并提供 iOS/Android 伴侣应用。编码类 agent 需在后端所在机器安装其 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 Agent 目录下的单聊、群聊与 Vue Flow 可视化工作流
- 接入 14 种编码 agent 集成，通过 Agent Manager 安装与更新 CLI
- 10 个即时通讯/协作平台的频道配置与网关自启动
- provider/model 管理、多 profile 与 token 用量/成本统计

## 适用场景

- 在一台机器上统一管理多个编码 agent 的会话与配置
- 把 agent 接入 Telegram/Discord 等平台做消息响应
- 用可视化工作流串联 outlining/起草/评审等多 agent 步骤
- 通过手机 App 跟进桌面端聊天与工作流进度

## 场景标签

`多智能体` `编码 Agent` `聊天机器人` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L43: |Multi-agent runtime|Connects the agents listed below with streaming responses, tool traces, generated-file preview
> L50: |Distribution|Run Studio on Windows, macOS, or Linux, or self-host with npm or Docker. Connect from the iOS or Andr
> L176: - Detect, configure, launch, and monitor the 14 coding-agent integrations listed above; install and update support

## 星数曲线

```mermaid
xychart-beta
    title "EKKOLearnAI/ekko-studio 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11498 --> 11897
    line [11531, 11722, 11740, 11747, 11752, 11766, 11774, 11777, 11783, 11787, 11794, 11797, 11808, 11812, 11810, 11815, 11819, 11828, 11833, 11834, 11844, 11846, 11851, 11855, 11858, 11864, 11864]
```

2026-11-07 11,531 → 2026-12-07 11,864（+333）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `ecaad1f42f29` · [字段定义](../../DATASET.md)*
