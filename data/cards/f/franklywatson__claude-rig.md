# franklywatson/claude-rig

⭐ 17 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/franklywatson/claude-rig) · 个人维护

**为 Claude Code 工具栈提供统一面板的编排器**

面向 Claude Code 用户的集成面板：会话启动时探测已安装的 rtk、jcodemunch、graphify、superpowers 等工具并接入统一面板；通过 PreToolUse/PostToolUse hooks 将 grep/find/cat/git 等命令改写路由到可用工具，运行 38 点预检查与 token 节省报告（/savings），并提供 loop-design、gated-plan、sdd+ 三个技能链。经 `rig init` 将 hooks、skills、agents、配置生成到项目 .claude/ 目录，通过 .harness.yaml 配置 block/advise/silent 三档执行级别。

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

- 会话启动探测已安装工具并自动接入，缺失时优雅降级
- PreToolUse hooks 将 shell 命令透明改写路由到 rtk/jcodemunch
- /savings 输出各层 token 报告，/verify-harness 提供 38 点预检查
- 类型化子代理（reviewer 不带 Edit/Write 工具）与 agent-teams 并行执行

## 适用场景

- 为 Claude Code 项目统一接入 rtk/jcodemunch/graphify 工具链
- 通过 hooks 强制执行 TDD/SDD 流程纪律与分支保护
- 查看会话中各工具层的 token 节省报告

## 场景标签

`编码 Agent` `Agent 框架` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L7: A cockpit for your Claude Code tooling stack.
> L31: - **Routing, not memory** — PreToolUse hooks steer every operation to the best
> L40: Rig installs the cockpit into a Claude Code project:

## 星数曲线

```mermaid
xychart-beta
    title "franklywatson/claude-rig 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-03 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `58bd7fe55932` · [字段定义](../../DATASET.md)*
