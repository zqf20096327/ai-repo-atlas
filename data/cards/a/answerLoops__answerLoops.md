# answerLoops/answerLoops

⭐ 33 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/answerLoops/answerLoops) · [官网](https://answerloops.com) · 组织维护

**从知识库自动草拟并审核回答的社区支持机器人**

answerLoops 用同一知识库服务社区频道（Discord/Slack/GitHub/Discourse/Circle 等）与网站访客：成员提问时由 AI 从文档草拟回复，第二个 AI 审核步骤将草稿与来源比对，人工审核通过后才发布；自动回复默认关闭，可按置信度阈值开启。文档未覆盖的问题进入共享队列，团队答案可保存为文章沉淀回知识库。提供 14 天免费托管试用，也可通过 npx 命令以 Docker Compose 自托管，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双 AI 流水线：草拟回复后由独立审核步骤对照来源校验
- 支持 MCP 服务器与 REST/TypeScript SDK，供外部 agent 检索知识库与创建工单
- 一个知识库同时覆盖社区频道与网站 AI Chat 组件
- 提供两个 Claude Code 技能用于实例安装与运维

## 适用场景

- 在 Discord/Slack 社区中自动回复成员的常见问题
- 为网站文档站添加基于自有知识库的访客问答
- 开源项目维护者沉淀工单答案为文章供后续复用

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L9:  AI support that answers your members' questions from your knowledge base, inside your community.
> L26: When a member asks a question, answerLoops drafts a reply from your knowledge base. A second AI review checks it ag
> L55: npx @answerloops/agent-sdk setup

## 星数曲线

```mermaid
xychart-beta
    title "answerLoops/answerLoops 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-12-17", "2026-12-19"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33]
```

2026-11-20 29 → 2026-12-19 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5aaeb0fbfb5b` · [字段定义](../../DATASET.md)*
