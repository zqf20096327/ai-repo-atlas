# EXXETA/exxperts

⭐ 548 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/EXXETA/exxperts) · [官网](https://exxperts.ai) · 组织维护

**桌面 AI 工作区：按项目分房间，带本地长期记忆**

开源桌面 AI 工作区（Electron，macOS/Windows/Linux），核心是“房间”机制：每个项目一个房间，聊天后几分钟内自动保存笔记到本地记忆文件，后续回答读取笔记并按需检索历史对话，用户可查看、编辑、撤销与删除笔记。支持接入自有 AI 订阅（ChatGPT Plus/Pro、Claude Pro/Max、GitHub Copilot）或 API key，换模型不丢记忆；提供定时任务、文件协作、Web 搜索、命令执行、MCP 服务器与 GitHub 技能导入，数据存于 ~/.exxperts，无账号无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 房间级长期记忆：自动存笔记，可查看/编辑/撤销/遗忘
- 切换模型保留记忆，支持 ChatGPT/Claude/Copilot 订阅或 API key
- 定时任务（单次/每日/每周）与 @ 跨房间提问
- 可执行命令、连接 MCP 服务器、导入 GitHub 技能，分级权限（Ask/Semi/Auto）

## 适用场景

- 为每个客户或项目建独立房间，积累上下文
- 用已有 ChatGPT/Claude 订阅管理本地文件与笔记
- 定时自动起草周报等重复性任务
- 本地保存记忆文件、无账号的隐私要求场景

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L3:  Make a room for a client, a trip or your finances. It learns as you chat, and you see and edit the notes it keeps.
> L32: A few minutes after an answer, the room saves short notes and shows what changed. It uses those notes in later answ
> L181: exxperts is free, and it needs no account with us. You pay only your AI provider, if it charges you. Learning coun

## 星数曲线

```mermaid
xychart-beta
    title "EXXETA/exxperts 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 458 --> 556
    line [466, 467, 468, 511, 516, 517, 518, 520, 521, 525, 539, 541, 543, 544, 545, 547, 548, 548]
```

2026-12-04 466 → 2027-01-02 548（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `ccdd94da6c78` · [字段定义](../../DATASET.md)*
