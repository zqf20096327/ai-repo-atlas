# phcp-tech/toolmaker-agent

⭐ 92 · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/phcp-tech/toolmaker-agent) · [官网](https://toolmaker.io) · 组织维护 · 中文 README

**Agentic AI 软件工程生命周期平台：人机协作管理结构化研发记录**

以类型化、可查询的记录形式管理产品、特性、需求、测试用例、缺陷与 UML/4+1 视图系统设计图，提供网页表单、LLM 对话代理与 MCP 服务器三种数据入口，后三者共享同一服务层与 SQLite 数据库。写操作走 propose-confirm 工具调用流程，需人工确认；MCP 暴露 48 个工具供编码代理直接读写。以单个自包含 Go 二进制交付（前端内嵌），首次启动自动建库并监听 28080 端口；聊天与工具调用需先配置 LLM 提供商，语义搜索为可选配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Product/Feature/Requirement/Testcase/Defect/UML 六类记录的 CRUD，含 OID、修订版本与乐观并发控制
- 4+1 视图以 Mermaid 渲染 7 种图类型，可导出 PNG/SVG
- MCP 服务器经 Streamable HTTP 暴露 48 个工具，供 Claude Code/Codex/DeepSeek Harness 使用
- 可插拔多提供商配置，含 Ollama/LM Studio 本地模式，可完全离线运行

## 适用场景

- 把代码代理产出的规格/计划落为可查询的结构化记录而非散落 Markdown
- 通过对话把讨论结论沉淀为需求与特性条目
- 让编码代理经 MCP 直接读写同一份需求数据
- 离线环境下用本地模型管理研发过程数据

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L11: Toolmaker Agent is an Agentic AI SDLC platform — humans and agents collaborate on the same structured data model.
> L13: It manages **Products, Features, Requirements, Test Cases, Defects, and UML/4+1-view system-design diagrams** as ty
> L43:  - Pluggable multi-provider configuration — OpenAI, Anthropic, Gemini, DeepSeek, Ollama, LM Studio, Hunyuan, Moonsh

## 星数曲线

```mermaid
xychart-beta
    title "phcp-tech/toolmaker-agent 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-11-08 92 → 2026-12-08 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `348988cf53c5` · [字段定义](../../DATASET.md)*
