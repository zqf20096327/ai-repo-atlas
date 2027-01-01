# monolexai/ox-runtime

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/monolexai/ox-runtime) · [官网](https://docs.monolex.ai/guides/ox-machines) · 组织维护

**跨机器运行 AI agent 并持久保存对话的 Rust 引擎服务**

ox-runtime 是 OX 的持久化 Rust 服务：在一台计算机上维持多个可恢复的对话，并允许父任务将工作委托给同一账号下登录的其他机器，各机器执行自身工具并把结果写入 SQLite。机器间经账号信令发现彼此，通过 WebRTC 数据通道传递任务与结果，连接中断后可自动重连并回传结果。安装 ox 客户端即附带该引擎；服务端无界面场景可单独安装 ox-runtime，也可用 Rust/Cargo 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一台机器上的服务保持多个对话开放，窗口关闭后可重新接入
- 跨机器任务委托：账号信令配对 + WebRTC 数据通道直传，断线后可恢复
- 每台机器以 SQLite 记录工作，结果与发起问题一同保存
- 远端 agent 权限设置：full/folder/off 三档限制

## 适用场景

- 让实验室另一台电脑读取本机没有的文件并把结果带回
- 在多台自有设备间并行运行 agent 会话并保留历史记录
- 给无屏幕的服务器安装纯工作端服务

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The engine of OX. It runs lightweight AI agents across machines and keeps the result with the question that starte
> L5: `ox-runtime` is a persistent Rust service. It keeps multiple conversations available on one computer and lets a pare
> L74: Compare the answer with the line in the file. One conversation can use several machines at the same time, and work 

## 星数曲线

```mermaid
xychart-beta
    title "monolexai/ox-runtime 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e0dbb1eada15` · [字段定义](../../DATASET.md)*
