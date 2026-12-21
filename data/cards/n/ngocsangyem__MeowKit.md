# ngocsangyem/MeowKit

⭐ 18 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ngocsangyem/MeowKit) · [官网](https://docs.meowkit.dev/) · 个人维护

**为 AI 编码 agent 安装技能/代理/规则/钩子工具包**

MeowKit 是面向 AI 编码 agent 的技能、代理、规则与钩子套件：以 .claude/ 为单一来源编写一次，通过原生 mewkit 二进制投射到 Claude Code、Codex、Cursor、Grok、Pi、OMP 各运行时各自读取的文件格式。安装后引导 7 阶段工作流，含 lint/测试/类型检查不通过时拒绝 commit/push、凭据文件读取拦截、双文件团队记忆机制；核心工作流不依赖外部服务。原 npm CLI 已停止维护，改用原生二进制分发。各运行时的强制执行程度不同，部分主机仅在 advisory 层面生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 122 skills、42 agents、6 rules、29 hook scripts，一次编写投射到 6 个运行时
- 7 阶段工作流：lint/测试/类型检查失败即拒绝 commit/push
- 凭据文件读取拦截与两文件团队记忆（decisions.md/gotchas.md）
- mewkit doctor 报告共存量、钩子削弱、规则完整性等环境问题

## 适用场景

- 在 Claude Code/Codex 等多个 agent 运行时间共享同一套团队规范与技能
- 通过钩子强制拦截提交前检查失败与凭据文件读取
- 为跨运行时项目生成统一的 project-context 约定文件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L22: MeowKit is a kit of skills, agents, rules and hooks for AI coding agents. The native `mewkit` binary installs it in
> L6:  122 skills &middot; 42 agents &middot; 6 rules &middot; 29 hook scripts
> L71: Enforcement differs by runtime. The credential read guard and the ship check are hooks on all six;

## 星数曲线

```mermaid
xychart-beta
    title "ngocsangyem/MeowKit 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-21"]
    y-axis "stars" 15 --> 19
    line [16, 17, 16, 17, 18, 18]
```

2026-11-22 16 → 2026-12-21 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `fa480d04b398` · [字段定义](../../DATASET.md)*
