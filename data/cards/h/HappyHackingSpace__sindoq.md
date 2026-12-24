# HappyHackingSpace/sindoq

⭐ 11 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/HappyHackingSpace/sindoq) · [官网](https://happyhacking.space) · 组织维护

**给开发者提供的 AI 代码沙箱执行库：一套 API 多后端隔离运行代码**

Go 语言沙箱库，为 AI 应用中的代码执行提供统一接口：支持 11 种隔离后端（Docker/Podman/Wasmer/nsjail/gVisor/Firecracker/Landlock/Seatbelt/Kubernetes/Vercel/E2B），自动检测编程语言，支持流式输出、异步执行、CPU/内存/超时资源限制与沙箱内文件读写，覆盖 Python/JS/Go/Rust 等 11 种语言，提供 Go 库与 CLI 两种使用方式。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种本地/云端隔离后端，统一 Go API 调用
- 自动检测编程语言并匹配运行时与容器镜像
- 流式 stdout/stderr 输出与异步执行
- CPU、内存、执行时间资源限制

## 适用场景

- 为 coding agent 提供隔离的代码执行环境
- CI/CD 中安全运行不受信任的代码片段
- 构建多租户的在线代码解释器服务

## 场景标签

 · 领域:开发工具/沙箱执行

## 证据(README 行号)

> L12: **AI Sandbox** - One API, anywhere.
> L32: - **Multi-provider support**: Docker, Podman, Wasmer, nsjail, gVisor, Firecracker, Landlock, Seatbelt, Kubernetes, 
> L178: │   ▸ Coding Agents                                                          │

## 星数曲线

```mermaid
xychart-beta
    title "HappyHackingSpace/sindoq 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-13 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b300f3d5187d` · [字段定义](../../DATASET.md)*
