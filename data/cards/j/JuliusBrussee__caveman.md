# JuliusBrussee/caveman

⭐ 123,696 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/JuliusBrussee/caveman) · [官网](https://docs.caveman.so/caveman) · 个人维护

**给编码代理缩减 token 用量的本地代理与技能**

Caveman 通过本地代理加提示技能两部分工作：让代理回复采用固定结构短句（代码与命令逐字保留），并在模型读取前压缩日志、JSON、CSV 等工具输出，原文留存本地可随时取回。由六个模块组成（Say less、Read less、Auto、Blocks、Waste fixes、Browse），各自可独立开关。一条 npx 命令安装，宣称支持 30+ 代理，本地运行、使用用户自己的密钥或订阅登录；仅 Auto 模块需要免费账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 51,90 位贡献者
- 涨星:近 1 天 **+418**(自 20261016 起算)
- 安装:npm 包 `@caveman-ai/cli@latest` 月下载无数据
- 平台:WINDOWS / LINUX · 协议:MCP

## 能力要点

- 回复按固定结构压缩，代码/命令/路径逐字保留
- 工具输出（日志/JSON/CSV/测试输出）在模型读取前压缩，原文存本地可恢复
- npx 一条命令安装，本地运行，使用用户自己的密钥与订阅
- 六个模块各自可开关（caveman status / caveman off）

## 适用场景

- 降低编码代理会话的 token 消耗与费用
- 压缩大型日志/JSON/CSV 工具输出再喂给模型
- 在不改动提示词的前提下让代理回复更短

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Caveman make your AI agent say less and read less. Code stay exact. Brain still big.**
> L62: After that, plain `claude` stays caveman'd. So do Codex, Gemini CLI, OpenCode, and 30+ more. It runs on your machin
> L73: |**Read less**|Logs, JSON, CSV, test output shrink before the model reads them. New in 5.0: a small model keeps onl

## 星数曲线

```mermaid
xychart-beta
    title "JuliusBrussee/caveman 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 113882 --> 124588
    line [115489, 115753, 116053, 116293, 116492, 116657, 114774, 118315, 118865, 119108, 119399, 119677, 119956, 120420, 120749, 121046, 121291, 121538, 121774, 121960, 122155, 122421, 122842, 123076, 123311, 123493, 123696]
```

2026-10-28 115,489 → 2026-11-30 123,696（+8,207）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `95ff1746630a` · [字段定义](../../DATASET.md)*
