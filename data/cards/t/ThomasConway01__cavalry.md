# ThomasConway01/cavalry

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/ThomasConway01/cavalry) · [官网](https://cavalry.run/) · 个人维护

**为服务器运维者提供本地 AI 模型协作的攻击事件响应 CLI**

以 Rust 编写的单文件命令行工具，用于入侵事件响应：从服务器日志中检测攻击并脱敏秘密信息，将事件切分为四类任务分发给 swarm 中其他机器，由各机器 GPU 上的本地安全模型分析攻击，返回经至少两方一致同意且在本机流量上回放验证的 nginx/Cloudflare/防火墙规则，应用前需用户确认。通过 Ollama 下载并运行模型，按显存/内存自动选择模型；支持私有 swarm、自建 relay、auto 模式与 Telegram 通知。许可为专有 Cavalry License，1.3.0 之前为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事件切分为 attack-analyst/mitigation-drafter/fp-verifier/ioc-extractor 四类角色任务
- 按显存五档自动选择本地模型，经 Ollama 下载运行
- 日志脱敏、规则需≥2 方同意并在本机日志回放验证后经确认才应用
- 支持私有 swarm、自建 relay、--json 脚本化与 llms.txt/AGENTS.md 供 agent 使用

## 适用场景

- 服务器遭受撞库、SQL 注入等攻击时生成并验证封禁规则
- 多台自有机器组成私有 swarm 协同响应事件
- 让空闲机器加入公共 swarm 帮助他人响应攻击

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: Cavalry is a source-available command line tool for incident response. It notices an attack in your server logs, tak
> L135: Five towers, one for each amount of memory. Under 8 GB runs gemma 4 e4b, 8 to 11 GB runs foundation-sec 8b, 12 to 

## 星数曲线

```mermaid
xychart-beta
    title "ThomasConway01/cavalry 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f2051f46f08f` · [字段定义](../../DATASET.md)*
