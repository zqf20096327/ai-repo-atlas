# boxlite-ai/boxlite

⭐ 2,815 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/boxlite-ai/boxlite) · [官网](https://boxlite.ai/) · 组织维护 · 中文 README

**给 AI agent 提供隔离 microVM 沙箱执行环境的嵌入库**

BoxLite 以硬件隔离 micro-VM（Box）为单元，运行任意 OCI 镜像，为 agent 提供可持久化的代码执行环境：agent 可安装包、写文件并跨轮次恢复状态。四种使用形态：作为库嵌入应用（Python/Node/Go/Rust/C）、单命令 CLI 运行、REST 服务模式、以及部署到自有 AWS/GCP 账户构建 agentic cloud。内置 egress 白名单、secret 注入等网络控制，需 KVM/Hypervisor.framework 支持硬件虚拟化。默认开启使用量上报，需显式设置环境变量关闭。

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

- 以库形式嵌入（Python/Node.js/Go/Rust/C），无需守护进程与 root 权限
- 运行任意 OCI 镜像，Box 状态跨停止/重启持久化
- egress 白名单与 host 代理层的 secret 注入
- 可部署至自有 AWS/GCP 账户，多 agent 框架已提供集成

## 适用场景

- 给 AI agent 提供隔离的代码执行沙箱
- 在本地笔记本或自建云上运行 agent 的工作负载
- 为多租户场景部署带共享控制平面的 VM 集群

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11:  The compute substrate for AI agents — light enough to embed on your laptop, elastic enough to power an agentic clo
> L140: |**Isolation & security**|a hardware-virtualized VM per box (KVM / Hypervisor.framework) · OS sandbox (seccomp / s
> L151: - **Pydantic AI** — `BoxLiteSandbox` runs agent commands and file edits in a local micro-VM

## 星数曲线

```mermaid
xychart-beta
    title "boxlite-ai/boxlite 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2704 --> 2825
    line [2714, 2725, 2734, 2740, 2748, 2750, 2753, 2758, 2760, 2762, 2765, 2766, 2769, 2773, 2779, 2785, 2789, 2792, 2793, 2797, 2802, 2814, 2815]
```

2026-12-02 2,714 → 2027-01-01 2,815（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5b7a6b160a56` · [字段定义](../../DATASET.md)*
