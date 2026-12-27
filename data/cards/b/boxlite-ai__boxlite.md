# boxlite-ai/boxlite

⭐ 2,802 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/boxlite-ai/boxlite) · [官网](https://boxlite.ai/) · 组织维护 · 中文 README

**给 AI Agent 提供硬件隔离微虚拟机沙箱的嵌入式运行时**

用 Rust 编写的 micro-VM 运行时，为 AI Agent 提供硬件隔离的沙箱执行环境：每个 Box 是带独立内核的 micro-VM，可运行任意 OCI 镜像，支持跨轮次持久化（保留安装的包与文件）。以库形式嵌入应用（无守护进程、免 root），也可作为 CLI 工具单命令运行，或以 REST 服务与多租户云形态部署到 AWS/GCP。提供 Python/Node.js/Go/Rust/C 五种 SDK，默认开启遥测，可通过 BOXLITE_TELEMETRY=off 关闭。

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

- 每个 Box 硬件隔离 micro-VM（KVM/Hypervisor.framework），独立内核
- 可嵌入为库使用，无守护进程、免 root；也提供 CLI、REST API 与五种语言 SDK
- 运行任意 OCI 镜像，支持 Box 状态持久化、QCOW2 磁盘、克隆与导入导出
- egress allow-list 网络限制与宿主代理层密钥注入

## 适用场景

- 为 Agent 框架提供代码执行沙箱，运行 Agent 生成的命令与文件编辑
- 本地笔记本或云端部署隔离执行环境
- 在自有 AWS/GCP 账户中搭建多租户 Agent 执行云

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11:  The compute substrate for AI agents — light enough to embed on your laptop, elastic enough to power an agentic clo
> L149: - **Pydantic AI** — `BoxLiteSandbox` runs agent commands and file edits in a local micro-VM

## 星数曲线

```mermaid
xychart-beta
    title "boxlite-ai/boxlite 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2687 --> 2807
    line [2697, 2704, 2711, 2714, 2725, 2734, 2740, 2748, 2750, 2753, 2758, 2760, 2762, 2765, 2766, 2769, 2773, 2779, 2785, 2789, 2792, 2793, 2797]
```

2026-11-28 2,697 → 2026-12-27 2,797（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `62aac270398e` · [字段定义](../../DATASET.md)*
