# leon-ai/leon

⭐ 17,795 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/leon-ai/leon) · [官网](https://getleon.ai) · 个人维护 · 中文 README

**开源个人 AI 助手：管理任务、记忆与工具执行**

Node.js 编写的开源个人 AI 助手，2024 年前发布后正在重写为 2.0 agentic 版本。内置持续的 agent 循环、隔离 worker 中的工具执行、渐进式上下文管理与多层记忆（临时上下文、持久事实偏好、每日摘要、按 profile 隔离）。提供原生技能（显式动作）与 agent 技能两类能力，Aurora 组件库在对话中渲染图表与表单等生成式 UI。支持本地与远程模型，可运行于自有机器。桌面端处于 pre-alpha，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 5.8 天,年发版 3,23 位贡献者
- 涨星:近 1 天 **+4**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- 自有 agent 循环：工具结果驱动决策，可从失败恢复，独立调用并发执行于隔离 worker
- 多层选择性记忆：按 profile 隔离，可回查原始对话细节
- Aurora 组件库提供对话内交互图表、表单与生成式 UI
- 提供 macOS/Windows/Linux 桌面安装包与源码运行方式

## 适用场景

- 让助手记住个人偏好并代办日常任务
- 连接 Spotify 等自有工具并执行计划
- 在本地机器上运行支持本地模型的个人助手

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L4:  Your open-source personal AI assistant.
> L88: A good model matters. So does everything around it. Leon has its own continuous agent loop, tool execution in isola
> L123: - **Personal AI should belong to you.** An assistant that knows you well will hold things that matter to you. That

## 星数曲线

```mermaid
xychart-beta
    title "leon-ai/leon 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 17712 --> 17805
    line [17719, 17727, 17731, 17730, 17734, 17741, 17748, 17753, 17762, 17763, 17764, 17770, 17775, 17773, 17777, 17778, 17783, 17788, 17790, 17789, 17790, 17792, 17793, 17798, 17796, 17795]
```

2026-11-26 17,719 → 2026-12-25 17,795（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ec44eb1f7fd9` · [字段定义](../../DATASET.md)*
