# BobWithHuman/withhuman-core

⭐ 21 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/BobWithHuman/withhuman-core) · [官网](https://withhuman.org/) · 组织维护

**为自主 AI 编码代理提供运行时安全拦截的工具**

WithHuman 在代理执行边界处实施用户意图控制：通过 hook 在工具调用运行前将其发送给判定引擎，追踪每次调用的来源（用户提示或代理读取过的某段文本），并对来自外部内容且超出用户请求的调用予以拒绝；引擎无法及时判定时也拒绝。默认以 shadow 模式记录不阻断，可切换 enforce 模式。支持 Claude Code、Codex、Cursor 等 7 种代理，提供桌面安装包与 Docker Compose 自托管引擎两种形态，判定模型 Jev 可用 API 或本地服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将每次工具调用追溯到其诱因（用户提示或被读取的具体段落）
- shadow/enforce 两级模式：先记录观察再启用阻断
- 支持 Claude Code、Codex、Cursor 等 7 种编码代理
- 判定模型可走 API 或本地部署（数据不出本机）

## 适用场景

- 防止代理被 README、issue、网页中的注入指令诱导执行越权操作
- 团队以 enforce 模式阻断代理对数据库和外部渠道的未授权调用
- 先用 shadow 模式观察代理日常操作再逐步启用拦截

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  A runtime security for autonomous AI coding agents.
> L36: - **Works with the agent you use** — Claude Code, Codex, Cursor, Hermes, OpenClaw, Copilot CLI,
> L44: A hook in your agent sends each tool call to the engine before it runs, and waits. The engine

## 星数曲线

```mermaid
xychart-beta
    title "BobWithHuman/withhuman-core 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-21"]
    y-axis "stars" 12 --> 22
    line [13, 14, 15, 21, 21]
```

2026-12-10 13 → 2026-12-21 21（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4611608c2336` · [字段定义](../../DATASET.md)*
