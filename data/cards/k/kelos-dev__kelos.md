# kelos-dev/kelos

⭐ 385 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/kelos-dev/kelos) · 组织维护

**为开发者在 Kubernetes 上编排自主 AI 编码 agent 的工作流框架**

以 Kubernetes Operator 形式运行的开源框架：通过 Task、Session、Workspace、AgentConfig、TaskPipeline、TaskSpawner 等 CRD 定义编码 agent 的工作内容与运行环境（仓库、文件、技能、工具、计算、环境变量与 Secret），控制器将资源转译为 Pod、Job、StatefulSet。支持 Claude Code、OpenAI Codex、Google Gemini、OpenCode、Cursor、GitHub Copilot CLI 与自定义 agent 镜像，可从 GitHub、Jira、Linear、cron 或 webhook 触发任务。安装需 Kubernetes 1.28+ 与 cert-manager，提供 CLI、Helm chart 与可选 Console 网页端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Kubernetes CRD 定义 agent 工作流，控制器转译为 Pod/Jobs/StatefulSets
- 支持 Claude Code、Codex、Gemini、OpenCode、Cursor、Copilot CLI 与自定义镜像
- 提供 npm 分发的第一方 /kelos 技能，由 agent 代为配置与操作集群资源
- 支持事件驱动任务、持久交互 Session、管道编排与仓库批量扇出

## 适用场景

- 把 issue、PR、webhook 或定时任务自动转成编码 agent 的修复任务
- 在共享集群上复用仓库、技能与凭证配置运行多个 agent
- 为多个服务仓库批量执行同一变更并产出 PR
- 通过终端或浏览器重连长时运行的交互式 agent 会话

## 场景标签

`工作流自动化` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Define and run coding-agent workflows on Kubernetes.
> L251: Kubernetes runtime settings. The controller turns Kelos resources into Pods,
> L262: |`AgentConfig`|Share instructions, skills, plugins, and MCP servers|

## 星数曲线

```mermaid
xychart-beta
    title "kelos-dev/kelos 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 361 --> 386
    line [363, 364, 365, 367, 369, 372, 373, 374, 376, 378, 381, 383, 384, 384]
```

2026-12-04 363 → 2027-01-02 384（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d6568997e58c` · [字段定义](../../DATASET.md)*
