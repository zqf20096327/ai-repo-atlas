# jaychouya/MemoryAgent

⭐ 58 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jaychouya/MemoryAgent) · 个人维护 · 中文 README

**给 AI Agent 与 IDE 提供本地长期记忆的侧车服务**

以 MCP 服务器与 HTTP API 形式运行的本地记忆层：把用户偏好、行为反馈、项目动态与外部引用四类记忆存为 Markdown+YAML 文件与 SQLite 索引，通过 FTS+向量+Rerank 召回并输出引用溯源（L0 原始会话片段）。提供三种用法：自带 Web UI 独立对话、接入 Cursor/Claude Code 等 MCP 客户端、HTTP API 供自研软件调用；配套 CCR 压缩与 Recall@5 评估。支持 15+ 大模型配置，Python 3.11+ 运行，MIT 许可。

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

- 四类型结构化记忆（用户画像/行为反馈/项目动态/外部引用）
- MCP 侧车与 HTTP API 两种接入方式，记忆存本地 Markdown 可用 Obsidian 编辑
- 召回输出 Memory Citation 与 L0→L1 溯源证据链
- Recall@5 黄金集评估与 400+ pytest 测试

## 适用场景

- 让 Cursor / Claude Code 跨会话记住项目偏好与禁忌
- 给自研 Agent 加一个独立可审计的长期记忆层
- 团队用 Markdown 集中管理项目规则并支持纠错
- 通过飞书/钉钉 webhook 接入同一记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **One memory layer. Any client — IDE, your own app, or built-in chat.**
> L50: 2. **MCP 侧车** — Cursor / Claude Code / Cline / Windsurf / 任意 MCP 客户端
> L116: MemoryAgent 不做终端、浏览器、Git 自动化；这些交给 Cursor、Claude Code、OpenHands、Aider。它只做一件稀缺能力：**把跨会话偏好、禁忌和项目决策变成可控、可解释、可迁移的记忆层**。

## 星数曲线

```mermaid
xychart-beta
    title "jaychouya/MemoryAgent 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-23 58 → 2026-12-25 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c658619db177` · [字段定义](../../DATASET.md)*
