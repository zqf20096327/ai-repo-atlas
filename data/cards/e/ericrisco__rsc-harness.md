# ericrisco/rsc-harness

⭐ 749 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ericrisco/rsc-harness) · [官网](https://ericrisco.github.io/rsc-harness/) · 个人维护

**给 AI 编码助手统一装上项目知识与技能的脚手架工具**

npm 包 @ericrisco/rsc，为 Claude Code、Codex 等 19 个助手目标安装统一的 harness：项目知识写入仓库内 02-DOCS/ wiki（可用 Obsidian 打开、兼容 Open Knowledge Format），技能从 273 个目录中按需渐进加载并经 symlink 共享，工具连接记录在 01-TOOLS/。安装流程先读项目证据、生成可审阅计划，用户接受后落盘，支持 rsc reassess 重估需求。可选接入自托管 rsc-brain MCP 知识服务器做跨仓库共享与同步；文档与 Brain 目前互不自动同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 先审阅计划后安装：Selected/Deferred/Excluded 三态处置与 SHA-256 计划 ID 确认
- 273 个技能渐进加载，各助手经 symlink 共享同一 .rsc/skills 基座
- 02-DOCS/ wiki 随代码版本化，兼容 Obsidian vault 与 Open Knowledge Format
- 可选连接自托管 rsc-brain 服务器（MCP），含字节级校验同步与冲突合并

## 适用场景

- 让多个 AI 编码助手共享同一套项目决策、规则与技能
- 新会话无需重建上下文，agent 从 02-DOCS/ 读取项目知识
- 团队把跨仓库通用的约定存入自托管 Brain 服务器
- 按项目目标审阅并控制 harness 组件的安装范围

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L38: |**rsc** (this repo)|The harness: skills and working methods for your assistants, plus each project's knowledge in 
> L67: rsc-harness makes that choice explicit. It reads evidence within your project root, asks about your goal
> L93: |**Skills**|A selection from 273 available skills, loaded progressively when relevant.|

## 星数曲线

```mermaid
xychart-beta
    title "ericrisco/rsc-harness 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 666 --> 756
    line [673, 676, 679, 681, 691, 698, 705, 707, 713, 718, 720, 722, 725, 726, 728, 731, 734, 740, 742, 744, 745, 746, 747, 748, 749, 749]
```

2026-11-27 673 → 2026-12-26 749（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `94455c54abf6` · [字段定义](../../DATASET.md)*
