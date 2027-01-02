# JustVugg/cubicle

⭐ 20 · JavaScript · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/JustVugg/cubicle) · [官网](https://justvugg.github.io/cubicle/) · 个人维护

**给开发者的像素风本地多 Agent 园区，让 AI 员工分工干活**

本地运行的像素风『AI 员工』管理界面：通过 Node 服务器在 127.0.0.1 提供网页，用户雇佣秘书、开发者、设计师等角色，每人绑定一个引擎（Claude Code、Codex 或本地模型）与独立模型，各自在 git 分支副本上工作，改动需经用户批准与测试后才可一键合并。机制包括任务看板、秘书分发任务、文件级冲突规避、手册页、语音播报与会议场景。限制：至少需已安装一个引擎；本地小模型响应慢；未支持无 WSL 的 Windows/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每人绑定引擎与模型，各占独立分支，文件级防冲突与排队
- 复用已订阅的 Claude Code/Codex 账号，不使用 API key
- 支持 Ollama/LM Studio/llama.cpp 等本地引擎并赋予工具循环
- 像素园区呈现，空闲角色自行散步、打球

## 适用场景

- 用多个 AI 开发者并行处理项目任务并逐一审核合并
- 让秘书 Agent 拆解大任务并分派给团队
- 订阅额度内驱动 Claude Code/Codex 干活而不产生 API 账单
- 在本地离线用 Ollama 模型试验多 Agent 协作

## 场景标签

`多智能体` `编码 Agent` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Each one gets a desk and runs on what you already have: your Claude Code or your Codex.
> L93: To use Cubicle you need at least one of these on your computer. Each person you hire runs on one of them, and you c

## 星数曲线

```mermaid
xychart-beta
    title "JustVugg/cubicle 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 20
    line [6, 8, 9, 10, 11, 12, 14, 16, 17, 18, 19, 19]
```

2026-12-04 6 → 2027-01-02 19（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `493c2384e440` · [字段定义](../../DATASET.md)*
