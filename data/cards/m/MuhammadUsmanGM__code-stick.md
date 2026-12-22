# MuhammadUsmanGM/code-stick

⭐ 66 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/MuhammadUsmanGM/code-stick) · [官网](https://www.npmjs.com/package/code-stick) · 个人维护

**把离线 AI 编码 agent 装进 U 盘，即插即用于任意笔记本**

一个 npm CLI 工具，将终端编码 agent opencode 与本地模型运行时 Ollama 预构建打包进 USB，为 Windows (x64/ARM64)、macOS (Apple Silicon/Intel)、Linux (x64/ARM64) 提供 6 个目标构建，目标机器无需安装任何东西。插入 U 盘后双击启动脚本即可在 127.0.0.1:11434 运行本地模型服务，退出后进程终止、主机无残留。默认推荐 Qwen2.5-Coder 7B 模型，提供模型目录管理、U 盘容量要求（8–128 GB）、USB 3.0 读取建议与 macOS Gatekeeper 限制说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 OS 目标预构建，目标机器零安装、主机无残留
- opencode + Ollama 从 U 盘本地服务 127.0.0.1:11434
- 提供模型目录（Qwen2.5-Coder 7B/14B/32B、Phi-3 Mini）与按需 add/remove-model 命令
- 11 个子命令覆盖安装、启动、体检、升级引擎等流程

## 适用场景

- 在物理隔离或受限机器（银行、国防、医院、实验室 VM）上使用 AI 编码助手
- 在借用的笔记本或学校电脑上运行而不在主机留下安装痕迹
- 处理保密代码（闭源客户、NDA）时不依赖云端 agent
- 无网络环境（航班、火车）下继续使用本地模型写代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: Under the hood it's opencode (terminal coding agent) talking to Ollama (local model runner), both pre-built for eve
> L101: - **Install machine:** Node.js 22.24.0+, 24.24.0+ (recommended), or 26.15.1+ within the respective LTS major. Use 

## 星数曲线

```mermaid
xychart-beta
    title "MuhammadUsmanGM/code-stick 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-13", "2026-12-22"]
    y-axis "stars" 64 --> 67
    line [65, 66, 66]
```

2026-11-23 65 → 2026-12-22 66（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b77f00f4f53b` · [字段定义](../../DATASET.md)*
