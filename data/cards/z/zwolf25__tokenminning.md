# zwolf25/tokenminning

⭐ 38 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/zwolf25/tokenminning) · [官网](https://medium.com/@zwolf25) · 个人维护

**降低 Claude Code token 消耗的方法论与配套工具集**

一套面向 AI 系统的 context engineering 方法论（tokenminning），核心主张是按需检索而非预加载上下文，配套提供标准库 Python 工具（如 claude-md-lint 审计脚本、context-threshold、cost-by-task、retrieval-gaps 等）与 13 项技术指南（Stub Pattern、Escalation Ladder、Scheduled Pull 等）。附案例研究与反例，并按 measured/estimated/single run/illustrative 标注证据强度。工具本地运行、只读，不发送数据给模型。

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

- claude-md-lint：只读审计 CLAUDE.md 上下文栈，标准库 Python 实现
- 13 项技术：按需检索、压缩、结构化、Escalation Ladder 分级加载
- 案例研究按证据强度标注（含失败案例），数据来源与方法可复现说明
- 工具本地运行、无网络调用，不向模型发送数据

## 适用场景

- 审计和精简我的 CLAUDE.md 常驻上下文
- 为 Agent 系统设计按需检索的上下文架构
- 统计我的会话 token 花费与检索缺口

## 场景标签

`提示工程` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Measured ways to cut Claude Code token use: small standard-library tools, fake demo data you can run in a minute, a
> L52: On your own setup, run `python3 tools/lint/claude-md-lint.py` with no arguments, apply one trim (delete a duplicate

## 星数曲线

```mermaid
xychart-beta
    title "zwolf25/tokenminning 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-09", "2026-12-29"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-30 36 → 2026-12-29 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c8fd96e9ce66` · [字段定义](../../DATASET.md)*
