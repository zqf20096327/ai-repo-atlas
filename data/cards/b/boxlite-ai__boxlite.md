# boxlite-ai/boxlite

⭐ 2,758 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/boxlite-ai/boxlite) · [官网](https://boxlite.ai/) · 组织维护 · 中文 README

**为 AI agent 提供可嵌入的硬件隔离微 VM 沙箱**

BoxLite 以库、CLI、独立服务器和云部署四种形态提供面向 AI agent 的 micro-VM 沙箱：每个 Box 以 KVM/Hypervisor.framework 硬件虚拟化运行任意 OCI 镜像，跨轮次持久化文件与安装的包，支持 seccomp/sandbox-exec 系统级沙箱、egress 白名单与宿主代理端密钥注入。提供 Python/Node.js/Go/Rust/C SDK 与 REST API，daemonless 无根权限嵌入，也可部署为多租户 agentic 云。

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

- 硬件隔离 micro-VM 运行任意 OCI 镜像（如 python:slim、node:alpine）
- Python/Node.js/Go/Rust/C 五种 SDK 加 CLI 与 REST API
- egress 白名单 allow_net 与宿主代理端 secret 注入
- Box 持久化：QCOW2 copy-on-write 磁盘、克隆与导出/导入归档

## 适用场景

- 给 agent 的代码执行与文件编辑提供隔离沙箱
- 在笔记本电脑上本地嵌入运行 agent 沙箱环境
- 在自有 AWS/GCP 账户部署多租户 agentic 云

## 场景标签

 · 领域:AI agent 基础设施/沙箱运行时

## 证据(README 行号)

> L11:  The compute substrate for AI agents — light enough to embed on your laptop, elastic enough to power an agentic clo
> L139: - **Pydantic AI** — `BoxLiteSandbox` runs agent commands and file edits in a local micro-VM
> L137: Agent frameworks run on BoxLite:

## 星数曲线

```mermaid
xychart-beta
    title "boxlite-ai/boxlite 星数(近 24 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 2617 --> 2770
    line [2629, 2636, 2640, 2649, 2656, 2661, 2665, 2668, 2680, 2683, 2684, 2687, 2690, 2697, 2704, 2711, 2714, 2725, 2734, 2740, 2748, 2750, 2753, 2758]
```

2026-11-11 2,629 → 2026-12-10 2,758（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6e154724d28e` · [字段定义](../../DATASET.md)*
