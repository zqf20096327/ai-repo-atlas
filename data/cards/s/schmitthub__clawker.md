# schmitthub/clawker

⭐ 61 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/schmitthub/clawker) · [官网](https://docs.clawker.dev) · 个人维护

**自托管沙箱平台：在 Docker 容器中隔离运行 AI 编码 agent**

开源自托管 CLI，将 Claude Code、OpenAI Codex 等编码 agent harness 运行在隔离的 Docker 容器中。内置控制平面容器与每容器 clawkerd 守护进程，提供默认拒绝的 eBPF L4-L7 防火墙、Envoy MITM 代理与域名解析限制；支持项目级镜像构建（预置 go/node/python 等语言栈）、宿主机设置/插件/skills 迁移入容器、Git 凭据与 SSH/GPG agent 转发、git worktree 管理及可选的 OTel+OpenSearch+Prometheus 监控栈。macOS/Linux 可用，Windows 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 harness 设计：Claude Code 与 OpenAI Codex 内置 bundle，可通过编写 bundle 接入任意编码 agent CLI
- 默认启用的 eBPF L4-L7 防火墙，逐连接裁决、未列域名 NXDOMAIN、非 root 运行 agent
- 宿主机浏览器认证代理，容器内一次登录并持久化于配置卷
- git worktree 命令与命令别名机制（go/claude/codex/wt）

## 适用场景

- 在隔离容器中运行编码 agent 以保护宿主机环境
- 为不同项目构建预装语言栈与指令的 agent 镜像
- 通过防火墙规则限制 agent 的出站网络访问
- 在 git worktree 中并行运行多个 agent 容器

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: <code>clawker</code> is a free, open-source, self-hosted AI coding agent sandbox — a CLI that runs agent harnesses l
> L13: - **Multi-harness by design** — `Claude Code` and `OpenAI Codex` ship as embedded **harness bundles**, and any codi

## 星数曲线

```mermaid
xychart-beta
    title "schmitthub/clawker 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-04", "2026-12-25"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-11-26 59 → 2026-12-25 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `793c86eab860` · [字段定义](../../DATASET.md)*
