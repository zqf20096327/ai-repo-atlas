# symfony/ai-demo

⭐ 48 · PHP · MIT · 推送 2026-12-21 · [GitHub](https://github.com/symfony/ai-demo) · [官网](https://symfony.com/packages/ai-demo) · 组织维护

**演示 Symfony AI 组件的 Symfony 应用示例**

官方 Symfony AI 组件的演示应用，以 Symfony 8.2 应用形式展示多组用例：RAG 知识问答（Symfony 博客、Wikipedia、YouTube、OCR 文档）、结构化输出（PHP 对象形式的菜谱与电影推荐）、多模态（网络摄像头描述、图像裁剪与编辑）、多 Agent 与 MCP（远程 MCP 工具调用、语音助手调度子 Agent）。通过 SSE 与 Mercure 推送回答进度到浏览器，另含 MCP 服务器示例与面向编码 Agent 的 AI Mate 命令行工具。需 PHP 8.4、Docker、OpenAI API key 方可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四组演示：RAG/结构化输出/多模态视觉/多 Agent 与 MCP
- SSE 与 Mercure hub 推送 Agent 每步工具调用与生成过程
- 内置 MCP 服务器示例（current-time 工具与 Movies MCP App）
- AI Mate CLI 为编码 Agent 提供 Symfony 专属工具

## 适用场景

- 学习 Symfony AI 组件的实际用法与配置
- 搭建带 RAG 的聊天机器人参考实现
- 测试 MCP 服务器与 MCP 客户端集成
- 为编码 Agent 配置 Symfony 项目专属工具

## 场景标签

`聊天机器人` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Symfony application demoing Symfony AI components.
> L26: * PHP >= 8.4
> L160:  * **Knowledge & Context** - one agent answering from the sources you switch on: the Symfony blog (RAG),

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-demo 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-11-26 48 → 2026-12-25 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b900f7792264` · [字段定义](../../DATASET.md)*
