# geanatz/curion

⭐ 33 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/geanatz/curion) · [官网](https://www.npmjs.com/package/@geanatz/curion) · 个人维护

**为 AI 编码 agent 提供项目级本地记忆的 MCP 服务器**

Curion 以 MCP stdio 服务器形式运行，向兼容的 AI 编码 agent 提供 remember/recall 两个单参数工具，使项目信息可跨会话保存与检索。数据存于项目目录 .curion/ 下的本地 SQLite 数据库；语义检索为可选项，启用后从 Hugging Face 下载嵌入模型并在设备端运行。本产品无内置模型提供方，需通过环境变量配置 OpenAI 兼容的第三方 API。要求 Node.js 22+ 与 MCP 客户端（如 Codex CLI、Claude Code）。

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

## 能力要点

- 以 MCP 服务器形式提供 remember/recall 两个工具
- 记忆存储于项目目录内的本地 SQLite 数据库
- 可选语义检索：嵌入模型下载后在设备端运行
- 无内置 provider，经环境变量配置 OpenAI 兼容 API

## 适用场景

- 让编码 agent 记住项目的 API 约定、测试框架等信息并在后续会话使用
- 多会话开发中避免重复向 agent 说明项目上下文
- 希望项目记忆以本地数据库形式留存

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Curion gives compatible AI agents project-local memory they can save and retrieve
> L6: Curion runs as an MCP server over stdio. Its `remember(text)` and `recall(text)`

## 星数曲线

```mermaid
xychart-beta
    title "geanatz/curion 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-16", "2026-12-21"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-22 32 → 2026-12-21 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a98958af6095` · [字段定义](../../DATASET.md)*
