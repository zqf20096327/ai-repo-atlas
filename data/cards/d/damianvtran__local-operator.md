# damianvtran/local-operator

⭐ 235 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/damianvtran/local-operator) · [官网](https://local-operator.com) · 个人维护

**本地 AI agent 运行时：托管多个协作 agent 并复用现有订阅**

Local Operator 是托管、监督和连接 agent 的运行时，以桌面应用、终端 UI（Textual）和 npm 分发。单会话可规划任务、运行工具并记忆过程；多个 agent 组成团队，经理向受工具限制的 worker 分派工作，会话间通过 hub/send 互发消息并可跨设备组网。执行写入或命令前需用户批准。接入已有 ChatGPT、Claude、Kimi、Grok、Z.AI、Qwen 等订阅或 API key，也支持 LM Studio、Ollama 等本地服务端。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 组织：经理/worker 角色、能力边界角色与可嵌套团队
- 会话间消息（hub/send）与多设备 p2p mesh（lop network）
- wake 调度、后台任务与移动端 web relay（lop mobile）
- 复用已有订阅账号登录，双账号轮换池与模型 fallback 链

## 适用场景

- 在一台机器上组建多个分工协作的 agent 团队
- 用已有 ChatGPT/Claude 订阅驱动 agent，不再单独购 API key
- 通过手机 web relay 查看和操控机器上运行的 agent 会话
- 让 agent 经批准后驱动本机 Chromium 浏览器执行操作

## 场景标签

`Agent 框架` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Local Operator** is the runtime that hosts, supervises and connects your
> L17: runs on your machine, asks before it writes or executes, draws on the ChatGPT,
> L68: and local server (LM Studio, Ollama, vLLM, llama.cpp). After sign-in **Aida**,

## 星数曲线

```mermaid
xychart-beta
    title "damianvtran/local-operator 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 217 --> 236
    line [218, 229, 231, 232, 234, 235, 235]
```

2026-11-06 218 → 2026-12-06 235（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `a95dee372b82` · [字段定义](../../DATASET.md)*
