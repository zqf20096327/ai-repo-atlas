# xencon/aixcl

⭐ 20 · Shell · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/xencon/aixcl) · [官网](https://www.xenithconsulting.com/) · 组织维护

**本地运行 LLM 的自托管 SDLC 平台：安全栈+推理+监控一体**

以 CLI 驱动的容器化自托管平台：一键初始化并启动由 Ollama（推理 API）、Open WebUI、HashiCorp Vault、PostgreSQL、pgAdmin、Grafana、Prometheus、Loki、Alertmanager 组成的本地栈，用于在本地运行 LLM 并支撑应用开发流程。强制安全机制包括 rootless Podman、GPG 签名提交、Vault 动态密钥与轮换、PostgreSQL SSL 与主机防火墙；支持 BYO 应用框架（从 Git URL 安装/脚手架应用）。要求 Linux（Ubuntu 22.04+）、Podman 或 Docker、GPG 2.2+，最低 4 核/8GB/32GB 磁盘；栈默认不装模型，需自行选择下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ./aixcl CLI 一键初始化/启动含 Ollama、Open WebUI、Vault、监控的全栈
- 强制安全机制：rootless Podman、GPG 签名提交、Vault 动态密钥自动轮换
- OpenAI 兼容推理 API（localhost:11434/v1/chat/completions）与模型管理命令
- BYO 应用框架：从 Git URL 安装、脚手架或管理已有应用

## 适用场景

- 在本地/内网环境搭建带密钥管理的自托管 LLM 开发栈
- 通过 Open WebUI 与本地模型交互测试推理
- 部署自己的应用并接入本地 LLM API
- 用 Grafana/Prometheus 监控栈运行状态

## 场景标签

`推理引擎` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Agentic SDLC. Bring your own app or create it from scratch.**
> L5: Run Large Language Models locally with HashiCorp Vault, GPG-signed commits, and rootless Podman.
> L191: |Ollama API|http://localhost:11434|No auth (localhost only)|

## 星数曲线

```mermaid
xychart-beta
    title "xencon/aixcl 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-20"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-21 19 → 2026-12-20 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d6f45c41008a` · [字段定义](../../DATASET.md)*
