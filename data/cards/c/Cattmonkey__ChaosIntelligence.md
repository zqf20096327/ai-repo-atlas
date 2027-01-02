# Cattmonkey/ChaosIntelligence

⭐ 451 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Cattmonkey/ChaosIntelligence) · [官网](https://chaosl.starsatai.com/) · 组织维护 · 中文 README

**智能体原生函数式编程语言：把智能体当函数调用**

Chaos 是一门函数式编程语言，在同一份 .chaos 程序中支持把智能体传给函数、把函数作为智能体工具，并提供 CLI、REPL、网页 IDE、目标驱动 Bot 与生成式 UI/HTML 报告。纯计算路径离线运行、无需模型密钥；调用模型需在 configure 中保存配置，密钥保留在源码之外。运行依赖 Python 3.9+，以项目 ZIP 包或源码仓库两种形式分发；许可为 Chaos No-AI-Training License 1.0，属带用途限制的源码可见许可，明确禁止用于模型训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 声明可像函数一样被 compose/map 调用，返回值可被普通函数核对
- 纯计算示例离线运行，无需网络与模型密钥
- 同一源码可在 CLI、网页 IDE、Python SDK 与 HTTP 接口中运行
- 支持 CPU/CUDA/Apple MPS GPU 计算（需相应依赖与授权）

## 适用场景

- 金额等关键计算交给代码、解释交给模型，并校验模型是否跳过计算
- 用 async/gather 并发调用多个评审智能体后交给复核角色
- 让 Bot 以计划-执行-验收循环持续跟进目标并持久化状态
- 生成可交互的 HTML 报告或实时页面展示程序结果

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Chaos 是一门智能体原生的函数式编程语言。** 在同一份 `.chaos` 程序里，你可以把智能体传给函数，也能把函数交给智能体当工具。
> L212: |工程嵌入|SDK 与 HTTP 接口共享语言及服务事件|Python SDK · HTTP API|

## 星数曲线

```mermaid
xychart-beta
    title "Cattmonkey/ChaosIntelligence 星数(近 14 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2027-01-02"]
    y-axis "stars" 352 --> 514
    line [365, 384, 417, 427, 437, 447, 452, 457, 472, 482, 483, 501, 451, 451]
```

2026-12-04 365 → 2027-01-02 451（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `9bb968dffe9a` · [字段定义](../../DATASET.md)*
