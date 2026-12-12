# azzammohammadalazzam4-maker/NEXUS-CODE

⭐ 6 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/azzammohammadalazzam4-maker/NEXUS-CODE) · 个人维护

**面向开发者的自主 AI 软件工程平台：规划任务并执行代码变更**

开源的自主 AI 软件工程平台：理解项目、规划工程任务、按任务将工作路由到合适的模型，执行真实文件修改与命令、运行测试、修复失败并报告结果。关键机制包括能力感知的自适应路由器（按任务类别、能力、延迟、成本选择模型，七种路由模式）、九类角色的多 Agent 系统、权限分级的沙箱化安全执行、OS 凭据管理器存密，以及 REST API、CLI 与 TypeScript SDK。项目处于早期开发阶段，无桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 provider 模型层：OpenAI、Anthropic、Gemini、Ollama、llama.cpp 兼容服务及任意 OpenAI 兼容端点
- 能力感知自适应路由器，按任务类别/能力/延迟/成本选择模型，七种路由模式
- Architect/Planner/Developer/Debugger 等 9 类多 Agent 系统，支持按 Agent 配置模型偏好
- 安全执行控制：trusted/restricted/sandboxed 权限档、路径限定、危险命令审批、API keys 存于 OS 凭据管理器

## 适用场景

- 让 AI 自主完成一个项目中的代码修改、测试与修复流程
- 按任务类型和成本策略在多个模型服务商之间自动路由请求
- 在受限/沙箱权限下安全地运行 AI 代码执行任务
- 通过 REST API 和 CLI 将工程自动化流程接入自有系统

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **NEXUS CODE** is an open-source, autonomous AI software engineering platform. It
> L22: - **Multi-provider by design** — OpenAI, Anthropic, Google Gemini, Ollama,
> L31: - **Multi-agent system** — Architect, Planner, Developer, Researcher, Debugger,

## 星数曲线

```mermaid
xychart-beta
    title "azzammohammadalazzam4-maker/NEXUS-CODE 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d66749263b01` · [字段定义](../../DATASET.md)*
