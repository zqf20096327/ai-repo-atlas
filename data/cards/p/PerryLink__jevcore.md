# PerryLink/jevcore

⭐ 94 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/jevcore) · [官网](https://www.npmjs.com/package/jevcore) · 个人维护 · 中文 README

**面向 agent 的类型化判定服务：输出校准概率而非文本**

为 DeepSeek Harness 及任意 MCP host 提供类型化判定层的插件集合：回答 noul（是/否）、choice、score 三类问题并返回校准概率，不生成散文。分四个包：框架无关核心、DSH 插件、MCP stdio 服务器、CLI。默认 provider 为离线 mock，所有外发默认关闭并逐特性打印 egress 报告；发送前执行敏感字段与密钥形态两轮脱敏。live 路由需显式配置 TypeSafe 或 OpenRouter 凭据。Node >=20（DSH 插件 ^24.22.3 || >=26.13.1）。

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

- 三个工具（jev_ask/jev_rank/jev_check）返回校准概率而非 prose
- 离线 mock 默认运行，逐特性 egress 报告与 opt-in 门控
- 发送前对敏感字段名与密钥形态做两轮脱敏，并声明其局限
- 核心与适配器分离，四包共享同一判定契约

## 适用场景

- 让 agent 在执行前对工具调用做是/否判定
- 在 CI 或脚本中从命令行调用类型化判定
- 为非 DSH 的 MCP host 接入同一套判定工具
- 审计 agent 系统中哪些数据会被发送出去

## 场景标签

 · 领域:LLM 基础设施/agent 工具

## 证据(README 行号)

> L15: Jev is not a chat model. It answers typed questions — `noul` (yes/no), `choice`, `score` — and returns
> L34: |`jevcore-dsh`|The DSH plugin: one service, three tools, two opt-in gates|You are running DeepSeek Harness|
> L35: |`jevcore-mcp`|The same three tools over MCP, with a stdio binary|Your host speaks MCP but is not DSH|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/jevcore 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 91 --> 112
    line [111, 110, 98, 93, 92, 93, 94, 94]
```

2026-12-03 111 → 2027-01-01 94（-17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `97bbea4875e0` · [字段定义](../../DATASET.md)*
