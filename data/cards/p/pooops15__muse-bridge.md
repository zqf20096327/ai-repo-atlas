# pooops15/muse-bridge

⭐ 50 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/pooops15/muse-bridge) · 个人维护

**把 Muse agent 变成 9Router 内可用模型供 Hermes 调用的桥接器**

基于文件队列的桥接程序：在无 API 的 Muse agent 与自托管 9Router 之间中转请求，使 Hermes 能像调用普通 API 模型一样使用 `ms/muse`，支持原生 tool calls、批量处理与图像理解。工作方式为 bridge 将请求写入 pending 队列文件，Muse 侧的 courier hook（长轮询）每秒检查并唤醒 worker，答案写回 done 队列。每轮约 20–30 秒，单轮上限 240 秒；需要 Muse 环境支持 hooks、VPS root 与 SSH 密钥。提供 Linux/macOS/Windows 自动安装脚本及英文/印尼语新手教程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件队列桥接，无需开放新端口
- 支持原生 tool calls 与图像理解，队列上限 20
- 自动安装脚本（Linux/macOS/Windows）并注册为常驻服务
- 英文与印尼语零基础教程及 7 项测试脚本

## 适用场景

- 让 Hermes 在 Telegram 上通过 9Router 调用 Muse agent
- 让 agent 真实检查 VPS 状态（磁盘、服务、日志）而非编造回答
- 在不开放新端口的前提下把 agent 接入模型路由

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Turn Muse (an AI agent) into a model inside 9Router, so Hermes can use
> L95: |**Bridge**|The small go-between program. In this project: receives requests and stores them as queue files|
> L203: 3. **Register the `muse` provider in 9Router** — through the

## 星数曲线

```mermaid
xychart-beta
    title "pooops15/muse-bridge 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 36 --> 51
    line [37, 38, 40, 41, 45, 46, 47, 49, 48, 50, 50]
```

2026-11-27 37 → 2026-12-26 50（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `19489b56b8e2` · [字段定义](../../DATASET.md)*
