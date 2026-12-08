# pipedude/yahont-ce

⭐ 59 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/pipedude/yahont-ce) · [官网](https://www.yahont.ai) · 组织维护 · 中文 README

**自托管企业知识平台：连接公司数据源，为团队与AI代理提供带出处的RAG检索与代理能力**

Yahont CE 是基于开源项目 Onyx（MIT）派生的自托管平台，定位为团队知识/上下文层：通过 30+ 连接器抓取公司数据源文档，分块、计算嵌入并写入混合索引（关键词+向量），回答附文档链接。提供 Agentic RAG 搜索、深度研究、带知识与指令的代理、网页搜索、MCP 服务器与客户端、代码沙盒执行、图像生成与语音模式。面向需要统一检索企业知识的团队，针对俄罗斯市场做了本地化（俄语界面/文档、本地模型网关与数据源连接器）。以 Docker Compose 部署，分标准（11 容器）与轻量（5 容器）两种模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 数据源连接器（Confluence/Jira/GitHub/Google Drive/IMAP/Yandex Disk 等），只读不改源数据
- 混合索引（关键词+向量）Agentic RAG，回答含来源链接
- 接入任意 LLM：RouterAI/Polza.ai/OpenRouter/OpenAI/Anthropic，本地走 Ollama/vLLM/LiteLLM/LM Studio
- MCP 双向支持：代理可连 MCP 服务器执行外部动作，也可作为知识源接入 Claude Desktop 等外部代理

## 适用场景

- 新员工对规章与流程文档提问，直接获得带出处答案
- 为客服、销售、IT 团队配置带专属知识与指令的代理
- 跨多个内部系统做统一搜索与交叉报表
- 团队只需 AI 聊天时用轻量模式快速试用

## 场景标签

`RAG` `AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L37: # Yahont — единый интерфейс к нейросетям и контекстный слой на базе всех источников данных вашей компании
> L54: Yahont основан на открытом исходном коде проекта Onyx.
> L226: Yahont запускается в Docker Compose в двух режимах: стандартном и лайт. Режим

## 星数曲线

```mermaid
xychart-beta
    title "pipedude/yahont-ce 星数(近 8 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-16", "2026-11-23", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-08"]
    y-axis "stars" 54 --> 60
    line [55, 56, 57, 58, 59, 58, 59, 59]
```

2026-11-08 55 → 2026-12-08 59（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `1e7317703526` · [字段定义](../../DATASET.md)*
