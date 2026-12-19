# jmagly/aiwg

⭐ 238 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/jmagly/aiwg) · [官网](https://aiwg.io) · 组织维护

**为已有 AI 编程工具提供可复用项目上下文与专家工作流的框架**

AIWG 以 agents、skills、rules、templates 等资产形式为 AI 编程助手提供项目上下文与专家流程（如安全审计、测试架构），通过 `aiwg use` 将 Markdown/YAML 源文件部署到各 provider 读取的路径，一套源适配 19 个命名集成加一个 generic 适配器。支持项目级、用户级镜像和全局三种部署范围，`.aiwg/` 目录持久化跨会话工件；另提供可选的 Cockpit 与自托管 Agentic Sandbox 隔离执行器，以及需显式 opt-in 的 Jev 决策卸载。通过 npm 全局安装，MIT 许可。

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

- 一套源文件部署到 19 个命名 provider 集成，另有 generic 适配器输出可移植文件
- Agents/Skills/Commands/Rules/Behaviors/Templates 六类构建块，工件经 .aiwg/ 跨会话延续
- Primary Author → Reviewers → Synthesizer → Approval → Archive 的多角色评审流程
- 可选 Cockpit + 自托管 Docker/KVM 沙箱执行器，带审计与控制路径验证

## 适用场景

- 让 Claude Code/Codex 等助手遵循团队的安全评审与测试流程
- 多个项目共享同一套 agent 指令与项目约定
- 为长期运行的 agent 搭建自托管的隔离执行环境

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: **Reusable project context and specialist workflows for the AI tools you already use.**
> L165: instructions to your provider: `aiwg use` copies markdown and YAML source files into the paths each provider reads
> L166: one source of truth works across 19 named provider integrations. A twentieth `generic` adapter emits portable file

## 星数曲线

```mermaid
xychart-beta
    title "jmagly/aiwg 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-28", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 229 --> 239
    line [230, 232, 233, 232, 233, 234, 235, 237, 238, 238]
```

2026-11-20 230 → 2026-12-19 238（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a9910d32feb6` · [字段定义](../../DATASET.md)*
