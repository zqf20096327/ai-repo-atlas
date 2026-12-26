# phcp-tech/toolmaker-agent

⭐ 92 · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/phcp-tech/toolmaker-agent) · [官网](https://toolmaker.io) · 组织维护 · 中文 README

**人机协作的 AI SDLC 平台：需求/测试/UML 结构化管理**

以 Go 单一可执行文件（内嵌 React 前端、SQLite 存储）交付的软件工程生命周期平台，将 Product/Feature/Requirement/Testcase/Defect/UML 图管理为带 OID、版本与父子关系的类型化记录，支持 Web UI 表单、LLM 对话代理（写入前需 propose-confirm 人工确认）与 MCP Server（48 个工具，供 Claude Code/Codex/DeepSeek Harness 直接读写）三种操作入口，并提供 RAG 语义搜索；LLM 与 Embedding 均为可插拔多 Provider 配置，未配置 Embedding 不影响其余功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web UI / LLM 对话 / MCP Server 三入口操作同一数据模型
- MCP Server 暴露 48 个工具（Streamable HTTP）
- 写入走 propose-confirm 工具调用流程，人工确认后才落库
- 支持 7 类 Mermaid 图的 4+1 视图，可导出 PNG/SVG

## 适用场景

- 团队以结构化记录管理需求、测试用例与缺陷
- 让编码代理通过 MCP 在终端直接读写需求数据
- 对话式生成 UML 设计图并导出图片
- 按语义查找相似需求而非仅关键词匹配

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L13: It manages **Products, Features, Requirements, Test Cases, Defects, and UML/4+1-view system-design diagrams** as ty
> L43:  - Pluggable multi-provider configuration — OpenAI, Anthropic, Gemini, DeepSeek, Ollama, LM Studio, Hunyuan, Moonsh
> L152: Every entity in Toolmaker Agent — Product, Feature, Requirement, Testcase, Defect, UML diagram — can be created, u

## 星数曲线

```mermaid
xychart-beta
    title "phcp-tech/toolmaker-agent 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-11-27 92 → 2026-12-26 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `36ed72cbcaac` · [字段定义](../../DATASET.md)*
