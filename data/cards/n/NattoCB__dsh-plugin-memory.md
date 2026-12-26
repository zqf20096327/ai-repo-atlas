# NattoCB/dsh-plugin-memory

⭐ 16 · JavaScript · MIT · 推送 2026-08-21 · [GitHub](https://github.com/NattoCB/dsh-plugin-memory) · 个人维护 · 中文 README

**给 DSH agent 加持久化五层记忆的插件**

DeepSeek Harness (DSH) 的记忆插件：以用户画像、项目索引+主题文件、按日日志构成五层分层存储，落在 ~/.dsh/memory 与 <cwd>/.dsh/memory。通过 cordis 的 agent/pre-step 接缝把相关记忆注入每次请求，ctx.tools.register 注册 memory_write/read/search/daily/forget/profile 六个 agent 工具；空闲 60 秒去抖后由 LLM 抽取持久事实。不配置 llm 路由时仍可用，仅退化为关键词相关性、禁用 LLM 排序与抽取。安装方式为 dsh plugin add，MIT 许可。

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

- 五层记忆模型，各层有独立写入路径、截断预算与注入规则
- 索引+主题文件拆分，索引硬性限制 200 行/40K 字符
- 每步相关性注入：LLM 排序或关键词评分两条路径
- 六个 memory_* agent 工具与空闲期 LLM 自动抽取

## 适用场景

- 让 agent 跨会话记住用户画像与项目上下文
- 为 DSH agent 提供可搜索、可截断的长期记忆
- 会话结束后自动沉淀值得保留的事实

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  DeepSeek Harness Plugin
> L16: > A persistent five-layer memory system for DeepSeek Harness (DSH): a user profile (L1), a per-project semantic ind
> L28: - 🛠️ **Six agent tools** registered via `ctx.tools.register` (`defineTool` from `@deepseek-ai/dsh-tools`):

## 星数曲线

```mermaid
xychart-beta
    title "NattoCB/dsh-plugin-memory 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-24 16 → 2026-12-26 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `37ba887c6aa8` · [字段定义](../../DATASET.md)*
