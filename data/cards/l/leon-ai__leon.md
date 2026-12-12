# leon-ai/leon

⭐ 17,773 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/leon-ai/leon) · [官网](https://getleon.ai) · 个人维护 · 中文 README

**开源个人 AI 助手：日常事务的对话式自动化**

个人 AI 助手项目，基于 Node.js 构建，目标是记住用户偏好并帮助完成日常事务。内置持续的 agent 循环、隔离 worker 中的工具执行、渐进式上下文管理与多层记忆（临时上下文、持久事实、每日摘要、按 profile 隔离）。支持本地与远程模型，可运行在用户自己的机器上。2.0 alpha 尚未发布，develop 分支开发中，现有文档多描述旧版本；桌面应用在计划中，当前可从源码运行未完成的新 web 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 5.8 天,年发版 3,23 位贡献者
- 涨星:近 1 天 **+4**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:—

## 能力要点

- 自有 agent 循环：行动-观察-恢复，独立工具调用在隔离 worker 中并发执行
- 多层记忆：临时上下文、持久事实偏好、每日摘要，按 profile 隔离
- Aurora 组件库支持对话中的图表、表单等生成式 UI
- 支持本地与远程模型，可完全运行在本机

## 适用场景

- 搭建一个可本地运行、数据自持的个人助手
- 让助手连接自己的工具（如 Spotify）并代为执行任务
- 在对话中生成趋势图表等可视化回答

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Your open-source personal AI assistant.
> L93: A good model matters. So does everything around it. Leon has its own continuous agent loop, tool execution in isola
> L128: - **Personal AI should belong to you.** An assistant that knows you well will hold things that matter to you. That

## 星数曲线

```mermaid
xychart-beta
    title "leon-ai/leon 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 17661 --> 17785
    line [17671, 17676, 17684, 17686, 17691, 17692, 17702, 17704, 17711, 17719, 17727, 17731, 17730, 17734, 17741, 17748, 17753, 17762, 17763, 17764, 17770, 17775]
```

2026-11-13 17,671 → 2026-12-12 17,775（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `54e4856c24dd` · [字段定义](../../DATASET.md)*
