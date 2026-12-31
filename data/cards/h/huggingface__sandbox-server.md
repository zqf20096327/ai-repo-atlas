# huggingface/sandbox-server

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/sandbox-server) · 组织维护

**为 hf sandbox 提供沙箱内命令执行、文件传输与端口转发的服务端**

Hugging Face Jobs 之上构建的沙箱服务端，以单个约 671KB 的静态二进制（x86_64 musl、零运行时依赖）形式分发，注入到任意含 /bin/sh 的 Docker 镜像中运行。同一二进制支持两种模式：Dedicated 模式下一个 job 即一个沙箱，用于 GPU 与不可信负载；Host 模式在一个 VM 内用 uid 隔离加 Landlock LSM 规则集承载多个轻量沙箱。提供命令执行（NDJSON 流式输出）、后台进程管理、文件 API、网络策略（seccomp + Landlock + connect supervisor）与空闲自动退出。客户端为 huggingface_hub.Sandbox。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一静态二进制，零运行时依赖，可在任意含 /bin/sh 的 Docker 镜像中运行
- 双模式：Dedicated 全隔离模式与 Host 模式（单 VM 承载多个 Landlock 隔离沙箱）
- 命令执行带 NDJSON 流式输出，支持后台进程的启动、列举与进程组终止
- 网络策略：无网络或白名单，由 seccomp、Landlock 与 connect supervisor 分层强制

## 适用场景

- 为 AI agent 提供隔离的云端代码执行环境
- 在单个 VM 上以低成本并行运行大量隔离的 CPU 沙箱
- 在不可信负载下按白名单限制出站网络访问
- GPU 任务与文件读写的沙箱化执行

## 场景标签

 · 领域:开发运维/沙箱基础设施

## 证据(README 行号)

> L3: The in-sandbox agent powering `hf sandbox` / `huggingface_hub.Sandbox` — isolated cloud
> L6: A single static binary (~671KB, x86_64 musl, zero runtime dependencies) that runs in **any**
> L15: - **Dedicated mode** — one job *is* one sandbox. Operations hit `/v1/exec`, `/v1/processes`,

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/sandbox-server 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-01 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `7577390e00be` · [字段定义](../../DATASET.md)*
