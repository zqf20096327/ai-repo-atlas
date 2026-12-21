# New1Direction/Recodeing

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/New1Direction/Recodeing) · [官网](https://new1direction.github.io/Recodeing/) · 个人维护

**可托管运行的编码 Agent：OS 沙箱隔离、限消费、留不可篡改日志**

以单个 Rust 二进制与终端 UI/桌面应用形式提供的编码代理：任务交给它后命令在操作系统沙箱（macOS Seatbelt、Linux confinement）内断网运行，禁止 git push，达到用户设定的花费上限即停止，所有消息与工具调用写入数据库层面不可改删的历史日志。支持 Claude/Gemini/ChatGPT 订阅登录、四家云 API key，以及通过 Ollama/LM Studio 接本地模型；--unplugged 模式减少规则提示、仅保留 execute_command 一个工具。macOS/Linux 提供一键安装脚本，源码构建需 Rust 1.92+ 与 C/C++ 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令在 OS 沙箱内默认断网运行，写入范围限于项目与指定目录
- 花费上限由 Kani 模型检查的规则判定，历史日志数据库拒绝改删
- 支持订阅计划登录、API key 与本地 Ollama/LM Studio 三类接入
- 双模型配对（--pair）与跨 provider 的 Swarms 协调器

## 适用场景

- 让 Agent 长时间无人值守跑任务，回来后核对不可改写的行为日志
- 在断网沙箱里让模型修测试、改代码，防止数据外泄
- 无 API key 时用本地 Ollama 模型运行编码任务
- 两个模型配对编码，一个执行一个复核 diff

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Give it a task and walk away. Its commands run in your operating system's sandbox with the network off, it can't pus
> L29: |**Commands run in the OS sandbox**|Seatbelt on macOS, confinement on Linux. A command can write only in the projec
> L118: recode --provider local --model qwen3:8b

## 星数曲线

```mermaid
xychart-beta
    title "New1Direction/Recodeing 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-21 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fbdbca2f9d1a` · [字段定义](../../DATASET.md)*
