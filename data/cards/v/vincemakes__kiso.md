# vincemakes/kiso

⭐ 99 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护 · 中文 README

**给开发者提供崩溃后可恢复的持久化编码 agent 运行环境**

以 2,200 行上限的 TypeScript 内核为底座的持久化 agent 框架：会话以 JSONL 日志追加式存储，崩溃或 kill -9 后可从已提交前缀恢复；支持审批模式链、后台任务、上下文自动压缩（上限 400K）、项目记忆笔记与五种内置扩展（MCP/skills/subagents 等）。在此内核之上提供终端与浏览器（本机 Web 应用）两形态的编码 agent，另以 SDK（kiso-runtime/kiso-core/provider 适配器）供自建 agent。仅支持 macOS/Linux，Node ≥ 22，暂不支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话持久化：崩溃或 kill -9 后 kiso resume 从已提交前缀继续
- 支持多模型接入：DeepSeek/Claude/GPT、ChatGPT 订阅登录、任意 OpenAI 兼容端点
- 浏览器版 kiso web 支持跨设备接管会话与 Work 之间互发消息
- 以 SDK 形式暴露会话存储、agent 工厂与类型化事件流供自建 agent

## 适用场景

- 在终端里运行编码任务，崩溃后无损恢复上下文
- 在手机或浏览器上接管并继续终端里开启的会话
- 基于 kiso-runtime SDK 自建持久化 agent

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: - **You build agents yourself.** The harness is a library: a durable session store, an agent factory and a typed ev
> L142: The agent is built on `@vincemakes/kiso-runtime`: a durable, append-only session store, an agent factory and a typ
> L5: **In your terminal or your browser. Any model you have. A `kill -9` costs you nothing.**

## 星数曲线

```mermaid
xychart-beta
    title "vincemakes/kiso 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-04", "2026-12-21"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99, 99]
```

2026-11-22 97 → 2026-12-21 99（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `64067e8d8639` · [字段定义](../../DATASET.md)*
