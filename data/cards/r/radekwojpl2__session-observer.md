# radekwojpl2/session-observer

⭐ 24 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/radekwojpl2/session-observer) · [官网](http://session-observer.ai/) · 个人维护

**本地仪表盘：实时观测 Claude Code、Codex 等 AI 编码 agent 的每次会话**

面向 AI 编码 agent 的本地实时观测仪表盘：安装后在 localhost:4777 提供网页界面，展示 Claude Code、Codex、OpenCode、pi、omp 五种 agent 的提示、工具调用、子代理、上下文占用与失败，含成本/令牌统计、会话对比、diff 查看与桌面通知；可选接本地或云端模型做会话摘要与错误解释。以 npm 包发布，零依赖，需要 Node.js 18+，数据留存本机，默认只监听 127.0.0.1，支持十种界面语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个仪表盘同时观测 Claude Code、Codex、OpenCode、pi、omp 五种 agent
- 逐轮查看提示、思考、工具调用与并行子代理，展示上下文占用与 diff
- 按天/agent/模型/项目/主题统计成本与令牌用量
- 可选模型摘要与错误解释，默认关闭；数据默认不发往外部

## 适用场景

- 同时跑多个编码 agent 时集中监控哪些会话需要我处理
- 按天、按模型、按项目核对 agent 使用成本与令牌
- 对比多次会话找出 agent 工作方式的改进点
- 排查某次失败发生在哪个工具调用

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: **One local dashboard for Claude Code, Codex, OpenCode, pi and omp.** Follow prompts, tool calls, model steps, subag
> L26: npx session-observer@latest install # every agent on this machine
> L99: - **Model** (optional, off by default): a local or cloud model sums up each session, tags the kind of work, and exp

## 星数曲线

```mermaid
xychart-beta
    title "radekwojpl2/session-observer 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 5 --> 25
    line [6, 7, 9, 11, 13, 14, 18, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-26 6 → 2026-12-25 24（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e60b8d15f006` · [字段定义](../../DATASET.md)*
