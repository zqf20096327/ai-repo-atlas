# Qredence/fleet-prime-agent

⭐ 23 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Qredence/fleet-prime-agent) · [官网](https://docs.qredence.ai/fleet-prime-agent/introduction) · 组织维护

**为 Prime Agent 提供本地浏览器界面的编码与研究工作区**

Fleet Prime 是一个本地工作区，用于在浏览器中打开项目并与 AI 编码代理对话：可查看代理读取文件、运行命令、编辑代码、生成子代理的过程，浏览工作区文件并检查生成产物，附带托管的 IPython 环境。界面运行固定版本的 Rust 基 Prime Agent 运行时（下载时校验 checksum 并缓存），兼容早期 TypeScript 运行时的设置与会话数据。要求 macOS/Linux（x64/ARM64）与 Node.js 22.12+；仅接受 loopback 连接，非安全沙箱。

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

- 浏览器界面实时展示代理的工具调用、命令、文件编辑与子代理活动
- 托管 IPython 环境支持交互式分析与文件操作
- 固定版本 Rust 运行时，下载时校验 checksum 并本地缓存
- 通过 legacy 兼容层支持早期 TypeScript 运行时的设置与会话数据

## 适用场景

- 在浏览器中跟随并管理 AI 编码代理对项目的修改
- 多项目间切换并恢复持久化会话
- 用 IPython 环境做交互式研究与数据分析

## 场景标签

`编码 Agent` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Fleet Prime is a local workspace for coding and research with AI. Open a project
> L5: commands, and produces results. Fleet provides the interface and runs the stock,
> L24: - Configure providers and models, and use planning and refinement flows in the

## 星数曲线

```mermaid
xychart-beta
    title "Qredence/fleet-prime-agent 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-26 22 → 2026-12-25 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a71f7f93bb52` · [字段定义](../../DATASET.md)*
