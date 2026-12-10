# National-Compute/sentrytower-scanner

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/National-Compute/sentrytower-scanner) · [官网](https://sentrytower.com) · 组织维护

**AI agent 集群扫描代码仓库并报告漏洞的 CLI**

SentryTower 是漏洞管理平台 SentryTower 的开源命令行扫描器部分：以攻击者视角读取仓库，输出含文件、行号、CWE 与证据的漏洞报告。机制上按文件数路由：≤1000 文件走确定性清单加 swarm 检查（含盲 triage、深度 agent 会话与第二次模型调用独立评审），更大仓库交给单个 Pi coding agent；所有模型调用经本地网关，执行美元成本上限与 token 上限。输出 JSON/SARIF/Markdown/HTML 五类文件，支持 GitHub code scanning 上传的 GitHub Action。以 git clone+install.sh、Docker 镜像或 uv/pipx 安装，无运行时 Python 依赖，需 Node.js、Pi agent、rigrep、fd。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI agent swarm 按安全信号排序检查代码单元，第二模型调用独立评审发现
- 本地网关强制美元成本上限与 token 上限，报告声明花费与停止原因
- 输出 SARIF 2.1.0 对接 GitHub code scanning，含 GitHub Action
- 支持 OpenRouter、任意 OpenAI 兼容端点及本地模型服务器（Ollama/vLLM/llama.cpp/LM Studio）

## 适用场景

- 在发布前用 CLI 审计仓库的 SQL 注入等 CWE 漏洞
- 在 CI 流水线中以退出码和 SARIF 结果做发布门禁
- 在预算上限内控制每次安全审计的花费

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Audit your code with a swarm of AI agents.
> L4:  SentryTower reads your repository the way an attacker would and reports each vulnerability
> L7:  This command-line scanner is the open-source part of SentryTower,
> L43: An inventory maps every code unit and its security signals. The swarm

## 星数曲线

```mermaid
xychart-beta
    title "National-Compute/sentrytower-scanner 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1b848863b023` · [字段定义](../../DATASET.md)*
