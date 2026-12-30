# damianvtran/local-operator

⭐ 234 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/damianvtran/local-operator) · [官网](https://local-operator.com) · 个人维护

**本地运行的 AI agent 编排枢纽：多智能体协作与常驻后台**

以运行时形式承载、监督并连接本地 AI agent：单个会话可规划工作、调用工具、浏览网页并记录过程；支持子代理并行分工、带能力边界（如 reviewer 只读）的角色体系、跨仓库会话互发消息、机器间 P2P mesh、定时唤醒与后台任务。可复用用户已有的 ChatGPT/Claude 等订阅登录，提供桌面端（npm）、TUI 安装脚本、手机 web 中继与 Chrome 扩展。许可为 MIT + MITNC-1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理组织：子代理并行、角色工具边界随深度继承、团队可嵌套
- 跨代理消息（hub/send）与多机 P2P mesh 配对
- 定时唤醒、后台任务与断点恢复的常驻机制
- 订阅账号登录（ChatGPT/Claude/Kimi 等）或 API key 或本地服务器接入

## 适用场景

- 在本机组建经理+工人的代理团队分工完成编码/评审任务
- 让定时唤醒的代理在后台持续跟进任务
- 多台设备间通过 mesh 管理与迁移 agent 会话
- 用手机 web 中继远程查看并操控本地会话

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A source-available AI agent hub: organizations of collaborating agents that run on your own machine, around the clo
> L12: **Local Operator** is the runtime that hosts, supervises and connects your
> L17: runs on your machine, asks before it writes or executes when you set Ask,

## 星数曲线

```mermaid
xychart-beta
    title "damianvtran/local-operator 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-30"]
    y-axis "stars" 231 --> 237
    line [232, 234, 235, 234, 235, 236, 235, 234, 234]
```

2026-12-01 232 → 2026-12-30 234（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `729de5daec29` · [字段定义](../../DATASET.md)*
