# sherwinvishesh/Intelligent-Model-Router

⭐ 1,090 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/sherwinvishesh/Intelligent-Model-Router) · [官网](https://sherwinvishesh.github.io/Intelligent-Model-Router/) · 个人维护

**本地为每个 prompt 打分的 LLM 路由器，帮 Claude 用户省钱**

imr 是在用户机器上运行的提示词路由器：内置的小模型（IMR-MODEL，840 MB 下载）对每个 prompt 读取难度分数（0-1）与 24 种工作类型，按可配置的 profile 将其发送到最低够用的模型档位。默认面向 Anthropic 的四个档位模型，也适配 OpenAI Codex 与 Google Antigravity；支持任务内不换模型、prompt 缓存触发降档、规则钉死、shadow 模式预演与团队级配置文件。要求 Python 3.11+，打分可跑 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型打分（难度分 + 24 类工作类型），默认无遥测、prompt 不出机
- imr claude/codex 命令包装编码工具会话，status bar 显示路由去向
- profile 分层（balanced/save-money/max-savings 等）与按类型、正则的规则
- 长会话机制：任务不中途换模型、按 prompt 缓存收益决定降档

## 适用场景

- 日常用 Claude Code 写码时自动把简单 prompt 降档以减少费用
- 团队通过仓库配置文件统一某些类型 prompt 的模型下限
- 用 shadow 模式先记录路由决策再决定是否启用

## 场景标签

`提示工程` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: `imr` is a free, open-source router. A small model on your computer reads each prompt you send, works
> L10: out what kind of work it is and how hard it is, and sends it to the cheapest model that will do it
> L13: the model changes. It works with Claude Code, with OpenAI Codex (GPT models) and Google Antigravity (Gemini

## 星数曲线

```mermaid
xychart-beta
    title "sherwinvishesh/Intelligent-Model-Router 星数(近 19 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 135 --> 1199
    line [223, 559, 682, 813, 831, 836, 940, 1027, 1111, 1110, 1107, 1102, 1103, 1102, 1097, 1094, 1092, 1090, 1090]
```

2026-12-13 223 → 2027-01-02 1,090（+867）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4a0cab7fbc26` · [字段定义](../../DATASET.md)*
