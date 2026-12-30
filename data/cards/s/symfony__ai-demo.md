# symfony/ai-demo

⭐ 48 · PHP · MIT · 推送 2026-12-29 · [GitHub](https://github.com/symfony/ai-demo) · [官网](https://symfony.com/packages/ai-demo) · 组织维护

**Symfony AI 组件的演示应用：聊天、RAG、多模态与多 Agent 示例**

基于 Symfony 8.2（PHP >= 8.4）构建的演示应用，展示 Symfony AI 组件的用法。包含 11 个用例，按四组组织：知识检索（RAG、Wikipedia、YouTube、OCR 文档）、结构化输出与决策、多模态与视觉（网络摄像头描述、图像裁剪与编辑）、多 Agent 与 MCP（远程 MCP 工具、语音助手、专家转接）。回答通过 Server-sent events 或 Mercure 推送到浏览器，嵌入向量存储于 PostgreSQL + pgvector。需配置 OpenAI API key 方可运行，另附 e2e 测试与 AI Mate 开发 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个演示用例覆盖 RAG、结构化输出、多模态、多 Agent 与 MCP
- 内置 MCP server（current-time 工具与 Movies MCP App）可用 MCP Inspector 测试
- 回答流式推送：Server-sent events 与 Mercure hub 两种通道
- AI Mate CLI 为编码 agent 提供 Symfony 专属工具与知识

## 适用场景

- 学习 Symfony AI 组件的实际配置与代码写法
- 参考 RAG 与向量存储在 Symfony 项目中的实现方式
- 体验多 Agent 转接与远程 MCP 工具集成的示例

## 场景标签

`多智能体` `RAG` `多模态` `教程课程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Symfony application demoing Symfony AI components.
> L160:  * **Knowledge & Context** - one agent answering from the sources you switch on: the Symfony blog (RAG),

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-demo 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-01 48 → 2026-12-30 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `0acf4306055f` · [字段定义](../../DATASET.md)*
