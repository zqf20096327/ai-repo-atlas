# aws-solutions/konductor

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/aws-solutions/konductor) · [官网](https://aws-solutions.github.io/konductor/) · 组织维护

**为 Kiro/Claude Code 安装多智能体团队，覆盖 SDLC 全流程**

Konductor 是一组以配置（prompts、skills、SOPs）形式安装在 Kiro 或 Claude Code 运行时上的 AI 智能体团队，包含编排器与产品经理、架构师、开发者、QA 等 9 个专项智能体，覆盖需求、设计、实现、测试到文档的软件开发生命周期。编排器拆解请求、分发任务、在阶段间校验交接结果，并强制审查门；内置 79 个技能与 19 个 SOP，覆盖威胁建模、IAM 策略、代码审查、E2E 测试等。安装方式包括引导脚本、Claude Code 插件市场、Kiro Power 与 cargo 源码构建，支持 Linux 与 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编排器拆解请求并分发到专项智能体，每个阶段有独立审查者校验
- 内置 79 个技能与 19 个 SOP（威胁模型、IAM、DynamoDB、E2E 测试等）
- 无独立基础设施，智能体以配置形式由 Kiro/Claude Code 运行时直接执行
- Workflow（Preview）以 YAML 定义阶段，逐阶段在全新会话中运行

## 适用场景

- 一次自然语言请求走完需求→设计→实现→测试流程
- 为涉及 auth、secrets、敏感数据的变更强制执行审查门
- 在 Kiro CLI 上学习多智能体协作的工作坊场景
- 用 YAML recipe 编排多阶段开发流水线

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A team of AI agents that takes your work from idea to reviewed code.**
> L43: - 🧠 **Expertise built in.** 79 skills and 19 step-by-step procedures (SOPs) cover threat models,
> L47: - 🪶 **No infrastructure.** Agents are configuration (prompts, skills, SOPs) that your Kiro or

## 星数曲线

```mermaid
xychart-beta
    title "aws-solutions/konductor 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 11 --> 18
    line [12, 13, 14, 15, 16, 17, 17]
```

2026-11-29 12 → 2026-12-28 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `048f43e0e3dd` · [字段定义](../../DATASET.md)*
