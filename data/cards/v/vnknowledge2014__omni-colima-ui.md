# vnknowledge2014/omni-colima-ui

⭐ 41 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vnknowledge2014/omni-colima-ui) · [官网](https://vnknowledge2014.github.io/omni-colima-ui/) · 个人维护

**管理 Colima/Docker/K8s/Linux VM 的原生桌面控制台**

基于 Tauri v2 + Svelte 5 + Rust 构建的桌面 GUI、TUI 与 CLI 控制平面，用于管理 Colima 实例、Docker 容器/镜像/卷/网络、Kubernetes 多资源浏览与 Lima Linux VM，并提供 Trivy 漏洞扫描、SBOM 导出与自愈规则。内置 Command Center AI 与 22 工具 MCP 服务器（cui mcp），支持配置到 Claude Desktop、Cursor、Windsurf、Zed、Claude Code 等 MCP 客户端；6 个 LLM provider、BYOK 本地优先。macOS/Linux 提供预编译安装包，官方 DMG 目前未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GUI/TUI/CLI 三形态控制平面，22 个 cui 子命令，Desktop 关闭时自动 Rust 独立回退
- 22 类型化 MCP 工具与 A2A v1.0、AG-UI v1.0 协议端点
- Trivy 漏洞扫描、CycloneDX/SPDX SBOM 导出、Compose 诊断与可撤销 AI Autofix
- UI 本地化 4 语言（en/ja/vi/zh），MIT 许可，零账号登录

## 适用场景

- 用图形界面管理本机 Docker 容器与 Kubernetes 集群
- 把容器运维操作通过 MCP 暴露给本地 AI 客户端调用
- 对镜像做漏洞扫描并导出 SBOM
- 在 NixOS 上声明式运行容器管理工具

## 场景标签

 · 领域:开发运维工具/容器管理

## 证据(README 行号)

> L5:  A native desktop GUI & local CLI control plane for Colima — manage Docker containers, Kubernetes clusters, Linux VM
> L86: |**GraphProtocol v2.2.0 Supergraph & AI**|Embedded 8-branch supergraph (**321 typed ops**: `system`, `colima`, `doc
> L120: **Native MCP Stdio Server (`cui mcp` or `colimaui mcp`)** — Exposes **22 typed JSON-RPC 2.0 MCP tools** (`colima_l

## 星数曲线

```mermaid
xychart-beta
    title "vnknowledge2014/omni-colima-ui 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 40 --> 42
    line [41, 41]
```

2027-01-01 41 → 2027-01-02 41（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1aaf011a6ad0` · [字段定义](../../DATASET.md)*
