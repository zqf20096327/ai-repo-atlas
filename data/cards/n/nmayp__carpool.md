# nmayp/carpool

⭐ 8 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/nmayp/carpool) · [官网](https://nmayp.vercel.app/docs) · 个人维护

**降低 LLM 调用成本的分组调用与校验工具，面向 Claude Code 用户**

Carpool 以 Claude Code 插件、CLI 与 Python/MCP 工具形式提供：将可合并的任务分组为一次模型调用，配合精确查找、上下文压缩、答案校验与失败重试等机制减少重复请求。README 给出在 12 个 SWE-bench Verified 问题上与多种委派方式的成对成本对比数据，并附理论论文与复现命令。需在 Claude Code 环境中安装插件使用，CLI 用于状态行显示 token 记录；离线 mock benchmark 无需 API 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务分组、去重、精确查找与编译函数减少调用次数
- 缓存、压缩与 prompt/历史裁剪减少上下文
- 成对回放、答案校验、重试与 fallback 质量检查
- 支持 OTLP/Langfuse/Helicone/LangSmith 日志导入

## 适用场景

- 在 Claude Code 中把多个相关小修复交给一个 helper 处理
- 通过代理或 Python 对应用中的模型调用做分组与校验
- 对编码会话做成对成本测量与复现

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L18: Where carpool sits: your agent or app sends tasks to the carpool policy (exact work as code, group the rest, trim t
> L74: The Claude Code skill and MCP tools help you send less repeated work to the model. The same building blocks can als
> L91: - **Model backends.** Signed-in Claude Code, Codex, and Gemini CLIs · Anthropic API · Anthropic Batches · OpenAI-co

## 星数曲线

```mermaid
xychart-beta
    title "nmayp/carpool 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-14 8 → 2026-12-18 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `10cfa29c538d` · [字段定义](../../DATASET.md)*
