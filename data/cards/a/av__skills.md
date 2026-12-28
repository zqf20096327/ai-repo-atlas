# av/skills

⭐ 31 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/av/skills) · [官网](https://github.com/av/skills) · 个人维护

**面向 Claude Code 等 coding agent 的技能库（27 个）**

一个面向 Claude Code、Codex、OpenCode、Cursor 等 coding agent 的技能（skills）集合，共 27 个，通过 npx skills add 按名称或通配安装到项目或全局。技能覆盖四类：子代理编排（有向图 workgraph、状态机 workmachine、限时迭代）、代码质量与测试（修复 AI 引入的坏模式、自主找 bug 流水线）、写作与研究（长文工厂、时间窗研究档案）、本地 LLM（Harbor 运行本地模型、拉取 llamacpp 模型）。也可手动把整个技能文件夹复制到 .claude/skills/ 或 .agents/skills/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 27 个技能，npx skills add 按名称或 '*' 全量安装
- 子代理编排：有向图节点门控、事件驱动状态机、限时迭代
- 自主 bug 狩猎流水线：并行发现、独立分诊、修复后审计
- 本地 LLM 技能：Harbor 运行本地模型与 llamacpp 模型拉取

## 适用场景

- 把多个 coding agent 作为子代理纳入编排工作流
- 对代码库做自主实验以优化单个指标
- 系统性修复 AI 生成代码中的重复逻辑与过度工程
- 从主题出发生成带来源的长文或研究报告

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6: A library of agent skills by @av for **Claude Code**, **Codex**, **OpenCode**, **Cursor** and other coding agents — 
> L30: 27 skills. Install any of them with `npx skills add av/skills --skill <name>`.

## 星数曲线

```mermaid
xychart-beta
    title "av/skills 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-20", "2026-12-27", "2026-12-28"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-29 28 → 2026-12-28 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c5b8ec18be71` · [字段定义](../../DATASET.md)*
