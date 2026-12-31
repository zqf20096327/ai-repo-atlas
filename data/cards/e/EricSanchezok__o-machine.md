# EricSanchezok/o-machine

⭐ 36 · Rust · MPL-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/EricSanchezok/o-machine) · 组织维护 · 中文 README

**跨设备跨机器运行的个性化个人 AI agent，Rust 内核**

以 Rust 微内核为核心的个人 AI agent 系统：内核保存会话历史、调度任务并调用语言模型决策。桌面端 Homie、移动端 Roamie 与 CLI 连接同一内核，实现跨设备延续；扩展以独立进程运行，可分布在多台机器上（浏览器、工作区、调度器、记忆、语音、推送、实体具身等），通过 om-ext/1 协议接入，支持用 Python/TypeScript/Rust SDK 自建扩展与技能定制。安装依赖 Linux/macOS 与 Docker Compose v2，桌面端与 Android APK 从 Releases 下载。附 arXiv 论文与调度策略评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 agent 跨设备与多机扩展接入（om-ext/1 协议）
- Rust 内核负责任务调度与会话历史，一条消息可重定向多个并行任务
- Embodied 扩展连接 Minecraft 与 LIBERO Kitchen 等模拟环境
- 提供 Python/TypeScript/Rust SDK 自建扩展

## 适用场景

- 在桌面、手机与终端间延续使用同一个个人 agent
- 把扩展部署到有文件/硬件访问权的多台机器上协同工作
- 让 agent 接入游戏或机器人模拟环境执行操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L1: O-Machine — Your personal AI agent, yours to shape.
> L88: O-Machine takes its name from Alan Turing’s 1939 *oracle machine*. A Rust kernel keeps the agent’s history, schedul
> L118: MPL-2.0 license&nbsp; · &nbsp;上海创智学院 · Shanghai Innovation Institute

## 星数曲线

```mermaid
xychart-beta
    title "EricSanchezok/o-machine 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 39
    line [3, 4, 34, 36, 36]
```

2026-12-19 3 → 2026-12-31 36（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `efaed49a1d97` · [字段定义](../../DATASET.md)*
