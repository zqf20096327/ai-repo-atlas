# MuhammadUsmanGM/code-stick

⭐ 66 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/MuhammadUsmanGM/code-stick) · [官网](https://www.npmjs.com/package/code-stick) · 个人维护

**把离线 AI 编程代理装进 U 盘，即插即用**

code-stick 是一个打包工具：把 opencode（终端编程代理）与 Ollama（本地模型运行时）预编译后写入 USB，支持 Windows/macOS/Linux 六个架构目标，目标机器零安装，拔出后主机无残留。提供 npx 安装器与 start/start/doctor/prune 等子命令，内置 Qwen2.5-Coder 7B/14B/32B 与 Phi-3 Mini 的选型目录，标明各模型的 U 盘容量与内存需求。限制：USB 2.0 加载大于 7B 的模型需长时间预热；macOS 启动器未公证需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- opencode + Ollama 预编译打包至 USB，六个 OS/架构目标，主机零安装
- 127.0.0.1:11434 本地服务，退出即杀进程、主机无残留
- 内置模型目录含 Qwen2.5-Coder 7B/14B/32B 与 Phi-3 Mini 及容量/内存对照
- doctor 子命令实时审计端口、Ollama、opencode 与模型库

## 适用场景

- 在无网络或受限的机器（银行、医院、实验室 VM）上使用 AI 编程代理
- 借用的公共电脑上运行代理而不在主机留下任何文件
- 代码涉及 NDA 或隐私时避免云端代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Cloud agents won't work. Installing Ollama + a 5 GB model on every machine you touch won't either. code-stick is th
> L27: Under the hood it's opencode (terminal coding agent) talking to Ollama (local model runner), both pre-built for eve

## 星数曲线

```mermaid
xychart-beta
    title "MuhammadUsmanGM/code-stick 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-24"]
    y-axis "stars" 64 --> 67
    line [65, 66, 66]
```

2026-11-25 65 → 2026-12-24 66（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c56a689beaa6` · [字段定义](../../DATASET.md)*
