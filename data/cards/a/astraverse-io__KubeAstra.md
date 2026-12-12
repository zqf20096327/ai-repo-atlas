# astraverse-io/KubeAstra

⭐ 10 · Python · Apache-2.0 · 推送 2026-10-25 · [GitHub](https://github.com/astraverse-io/KubeAstra) · [官网](https://kubeastra.io) · 组织维护

**Kubernetes 集群故障的自然语言排查助手**

以自然语言排查 Kubernetes 集群问题的助手：结合 live kubectl 访问与可插拔 LLM（Gemini/Claude/GPT/本地 Ollama），通过多步 ReAct 循环做根因分析并给出修复命令，写操作经 dry_run 与确认门控。提供签名 macOS 应用、团队部署的 Web UI、IDE/MCP 接入三种形态；内置 57 个工具（集群检查、AI 分析、Helm、告警、GitOps），GitOps 修复以 PR 形式提交且永不自行合并。Python 3.11+ 与 Next.js 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多步 ReAct 调查循环，推理步骤经 Investigation Trail 实时可见
- 57 个内置工具：live 集群检查、RAG 错误分析、11 类错误修复 playbook、Helm/告警/GitOps 工具
- GitOps 修复以 PR 提交，写路径不含 LLM，合并仅由人工完成
- 支持本地 Ollama 运行，数据不出集群

## 适用场景

- 凌晨排查生产环境 Pod 崩溃、OOMKilled 等故障
- Alertmanager 告警自动分流调查并回传 Slack/PagerDuty
- GitOps 工作流中以 PR 形式提交集群修复
- 在 Cursor/Claude Desktop/VS Code 内经 MCP 排查集群

## 场景标签

 · 领域:DevOps/Kubernetes 运维

## 证据(README 行号)

> L14: An AI-powered Kubernetes troubleshooting assistant that lets teams investigate, diagnose, and resolve cluster issue
> L16: Combines live `kubectl` access with pluggable LLM providers (Gemini, Claude, GPT, or a fully local Ollama model) fo
> L33: - **Get root-cause analysis** — not just logs, but AI-synthesized explanations of what's wrong and why

## 星数曲线

```mermaid
xychart-beta
    title "astraverse-io/KubeAstra 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8b127c4fa8ea` · [字段定义](../../DATASET.md)*
