# schmitthub/clawker

⭐ 61 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/schmitthub/clawker) · [官网](https://docs.clawker.dev) · 个人维护

**在 Docker 容器中隔离运行 AI coding agent 的自托管 CLI**

自托管的沙箱 CLI，将 Claude Code、OpenAI Codex 等 agent harness 以 bundle 形式嵌入，在隔离的 Docker 容器中运行，面向需要在本机安全运行 coding agent 的开发者。机制包括：每容器 clawkerd 守护进程与宿主机控制平面、默认启用的 L4-L7 eBPF 防火栈（默认拒绝、Envoy MITM、非 root 用户运行）、Git 凭据转发与浏览器登录代理、项目级命名空间隔离、worktree 管理。要求宿主机安装并运行 Docker；macOS 已全面测试，Linux 可用，Windows 暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 harness 设计：Claude Code 与 OpenAI Codex 内嵌 bundle，可自写 bundle 接入任意 coding-agent CLI
- 默认启用 eBPF L4-L7 防火栈，代理以非 root 用户运行、逐连接放行判定
- Git SSH/GPG 凭据转发与浏览器认证代理，登录状态在容器重建后保留
- TUI 配置编辑器与 OTel+OpenSearch+Prometheus 可选监控栈

## 适用场景

- 在本机容器中隔离运行 Claude Code/Codex 处理私有仓库代码
- 为不同项目按语言栈构建定制 agent 镜像
- 用 git worktree 工作流并行跑多个 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: <code>clawker</code> is a free, open-source, self-hosted AI coding agent sandbox — a CLI that runs agent harnesses l
> L15: - **Per-host clawker control plane** (`clawker-controlplane` container) runs as a long-lived supervisor — it owns t

## 星数曲线

```mermaid
xychart-beta
    title "schmitthub/clawker 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 57 --> 62
    line [58, 59, 60, 61, 61]
```

2026-11-06 58 → 2026-12-06 61（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `130358d82255` · [字段定义](../../DATASET.md)*
