# kdeps/kdeps

⭐ 40 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/kdeps/kdeps) · [官网](https://kdeps.com) · 个人维护

**在自有硬件上用 YAML 声明式编排 AI 工作流的开源运行时**

开源 AI 工作流与 agent 运行时：用户以 YAML 文件编写工作流步骤（校验、模型调用、工具、HTTP、SQL、脚本），单个二进制在本机运行，支持 API、聊天监听器（Telegram/Slack/Discord/WhatsApp/webhook 等）与 MCP/A2A 对外服务。默认通过 llamafile 与 Ollama 运行本地模型，可离线，也可配置云模型。内置队列、重试、鉴权、限流与加密密钥库；工作流可打包为容器镜像、含模型的二进制或可启动 ISO。提供 kdeps test 运行 evals、kdeps store 付费包分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明式工作流，步骤按固定顺序运行，agent 循环有轮数上限
- 默认本地模型（llamafile/Ollama），可完全离线运行
- 内置服务器：API、队列、重试、鉴权、限流与多种监听器
- 可打包为容器、含模型的单二进制、ISO 或 Kubernetes 部署

## 适用场景

- 把内部流程编排成可离线运行的 AI 工作流服务
- 在自有基础设施上部署 Telegram/Slack 等渠道的 agent 机器人
- 基于自有文档搭建离线 RAG 问答 agent
- 为 Claude/Cursor 等 MCP 客户端提供工具服务

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  kdeps is an open-source runtime for AI workflows and agents.
> L39: - **Your hardware, your data.** Local models through llamafile and Ollama are the default. Nothing leaves your netw

## 星数曲线

```mermaid
xychart-beta
    title "kdeps/kdeps 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-30", "2027-01-02"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-12-04 38 → 2027-01-02 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6520436671b8` · [字段定义](../../DATASET.md)*
