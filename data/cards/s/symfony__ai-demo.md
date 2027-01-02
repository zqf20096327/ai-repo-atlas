# symfony/ai-demo

⭐ 48 · PHP · MIT · 推送 2026-12-29 · [GitHub](https://github.com/symfony/ai-demo) · [官网](https://symfony.com/packages/ai-demo) · 组织维护

**演示 Symfony AI 组件的示例应用：聊天、RAG、多模态、多代理**

基于 Symfony 8.2 与 PHP >= 8.4 的演示应用，展示 Symfony AI 组件的用法。包含按知识源（博客 RAG、Wikipedia、YouTube、OCR 文档）切换回答的 Agent、结构化输出、图像编辑与语音转写等多模态示例、多代理协作与远程 MCP 工具调用、终端编码代理，以及向编码代理提供 Symfony 项目知识的 AI Mate CLI。需要 OpenAI API Key，通过 Docker Compose 运行 PostgreSQL（pgvector）与 Mercure hub。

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

- 11 个用例覆盖 RAG、结构化输出、多模态、多代理与 MCP
- 终端编码代理可读写目录文件并复用各 demo 工具
- AI Mate CLI 向编码代理提供项目级 Symfony AI 工具
- 内置 MCP 服务器演示 current-time 工具与 Movies MCP App

## 适用场景

- 学习 Symfony AI 组件的配置与用法
- 本地体验聊天机器人、语音助手和图像编辑示例
- 为自己的项目搭建 AI Mate 编码代理工具链

## 场景标签

`聊天机器人` `RAG` `多模态` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Symfony application demoing Symfony AI components.
> L160:  * **Knowledge & Context** - one agent answering from the sources you switch on: the Symfony blog (RAG),
> L166:  * **Multi-Agent & MCP** - a chat drawing its tools from remote MCP servers, a voice assistant that delegates to

## 星数曲线

```mermaid
xychart-beta
    title "symfony/ai-demo 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-04 48 → 2027-01-02 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `818ab65b7176` · [字段定义](../../DATASET.md)*
