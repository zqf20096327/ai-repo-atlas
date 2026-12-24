# Leonardo1387/tlamati

⭐ 4 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Leonardo1387/tlamati) · 个人维护 · 中文 README

**面向终端的本地优先 agent 运行框架：以更低 token 成本跑代理任务**

围绕 LLM 的 agent harness，用 Python（stdlib+httpx）实现循环、工具、沙箱、权限与审计。核心机制包括 cache-safe 上下文压缩、handoff-reset 会话延续、SQLite append-only 审计、bubblewrap 沙箱、MCP 客户端（stdio+HTTP）与持久记忆。通过 pip 或引导脚本安装，需 Python 3.12+，可选 bwrap 与 ripgrep。BSL 1.1 许可：个人免费，组织使用需授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- cache-safe compaction 与 handoff-reset 上下文管理（92-95% cache_read）
- SQLite append-only 审计账本，不可禁用
- MCP 客户端支持 stdio 与 Streamable HTTP，meta-tools 控制上下文占用
- 支持任意 OpenAI-compatible provider，附 Anthropic 原生适配器

## 适用场景

- 在终端以 agent 方式自动完成代码修复等任务
- 需要审计与权限控制的长时程 agent 运行
- 接入本地或第三方 OpenAI-compatible 模型端点

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Local-first, provider-agnostic **agentic harness**. The model is a plugin.
> L5: Tlamati is the scaffolding around an LLM: the loop, the tools, the sandbox, the
> L51: Any OpenAI-compatible provider works, not just OpenRouter (DeepInfra, Together,

## 星数曲线

```mermaid
xychart-beta
    title "Leonardo1387/tlamati 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `76d40ba682d1` · [字段定义](../../DATASET.md)*
