# vnknowledge2014/colima-ui

⭐ 41 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/vnknowledge2014/colima-ui) · [官网](https://vnknowledge2014.github.io/colima-ui/) · 个人维护

**管理 Colima/Docker/K8s/Linux VM 的原生桌面 GUI 与 CLI**

基于 Tauri v2 + Svelte 5 + Rust 的 Colima 桌面控制平面，覆盖容器/镜像/卷/网络生命周期、Compose 诊断与自动修复、K8s 多资源浏览与 pod exec、Lima VM 管理、Trivy 漏洞扫描与 SBOM 导出。提供 GUI、Ratatui TUI 和 22 个子命令的 `cui` CLI（桌面关闭时回退到独立 Rust 执行），并通过内置 MCP 服务器（22 个工具）、A2A 与 AG-UI 协议向 Claude Desktop/Cursor 等 AI 客户端暴露操作接口，支持本地 Ollama 模型与 BYOK 本地优先。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker/Compose/K8s/Lima VM 的全生命周期图形化管理与 PTY 终端
- 统一 `cui` CLI（22 子命令）+ TUI，Desktop 开启时 <5ms 本地 HTTP 通道
- 内置 MCP Stdio/HTTP 服务器（22 工具）、A2A v1.0 与 AG-UI 协议
- Trivy 漏洞扫描、SBOM 导出、Falco 事件流与 Detonation 沙箱

## 适用场景

- 在桌面 GUI 里统一管理本机容器、K8s 集群和 Lima 虚拟机
- 把容器运维操作通过 MCP 接入 Claude Desktop/Cursor 等 AI 客户端
- 用 Trivy 扫描镜像并导出 SBOM 做安全审计
- 用 Compose 诊断与 AI Autofix 修复 YAML 配置问题

## 场景标签

 · 领域:开发运维/容器管理

## 证据(README 行号)

> L5:  A native desktop GUI & local CLI control plane for Colima — manage Docker containers, Kubernetes clusters, Linux VM
> L86: |**GraphProtocol v2.2.0 Supergraph & AI**|Embedded 8-branch supergraph (**321 typed ops**: `system`, `colima`, `doc
> L90: |**100% Free & Open Source (MIT)**|All features unlocked out of the box with zero account or sign-in required and s


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `10887d588aaa` · [字段定义](../../DATASET.md)*
