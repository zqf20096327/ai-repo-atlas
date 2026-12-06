# ZaxbyHub/opencode-swarm

⭐ 556 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ZaxbyHub/opencode-swarm) · 组织维护

**OpenCode 插件：把单次 AI 编码会话组织成带门禁的多 agent 团队**

为 OpenCode 提供的插件，将单个 AI 编码会话转换为以架构师 agent 协调的专业化 agent 集合：coder 写代码、reviewer 审查、test_engineer 写跑测试、critic 系列做门禁校验，代码须通过 reviewer 与测试工程师批准后才交付。包含 shell 写操作静态检测、写入范围强制、SAST/密钥扫描、可恢复会话（状态存于 .swarm/）、13 种语言解析校验配置，以及 gated GitHub Action 与 GitLab/GitHub PR 集成。安装需 Bun >= 1.3.13 或 Node.js >= 22.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多角色 agent 门禁流水线：reviewer + 测试工程师批准前代码不交付
- shell 写操作静态分析与范围感知的破坏性命令拦截
- 13 种语言 profile 与 tree-sitter 跨 20 个语法的解析校验
- Epic 模式将计划拆为无文件冲突的任务并行波次，各 coder 在隔离 worktree 工作

## 适用场景

- 让 AI 编码会话经过独立的审查、测试与安全门禁再合入
- 在 GitHub/GitLab 上以 gated workflow 跑实现流水线并产出证据 PR
- 多任务计划在隔离 worktree 中并行执行且互不覆盖文件

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L13: OpenCode Swarm is a plugin for OpenCode that turns a single AI coding session into an **architect-led team of speci
> L25: Most AI coding tools let one model write code and ask that same model whether the code is good. That misses too muc
> L51: > **The Swarm architect coordinates all internal agents automatically.** You never manually switch between internal

## 星数曲线

```mermaid
xychart-beta
    title "ZaxbyHub/opencode-swarm 星数(近 23 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 507 --> 560
    line [511, 518, 522, 523, 526, 527, 529, 531, 533, 536, 537, 540, 539, 540, 542, 544, 545, 548, 549, 550, 551, 555, 556]
```

2026-11-06 511 → 2026-12-06 556（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `162147f6b250` · [字段定义](../../DATASET.md)*
