# phcp-tech/toolmaker-agent

⭐ 92 · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/phcp-tech/toolmaker-agent) · [官网](https://toolmaker.io) · 组织维护 · 中文 README

**人机协作的 AI SDLC 平台：把需求/设计等沉淀为结构化记录**

以结构化数据模型管理 Product/Feature/Requirement/Testcase/Defect 与 UML（4+1 视图、Mermaid 渲染、PNG/SVG 导出），每条记录带 OID、修订与乐观并发控制。提供三种操作入口：Web UI 表单、LLM 对话代理（每次写入走 propose→confirm 人工确认流程）、MCP Server（48 个工具，供 Claude Code/Codex 等编码代理直接读写）。以 Go 编译的单体可执行文件分发，内嵌 React 前端，存储用 SQLite；聊天与 MCP 不依赖嵌入配置即可工作，语义检索为可选功能。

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

- Web UI / LLM 对话代理 / MCP Server 三入口共用同一服务层与数据库
- 每次 LLM 写入须经 propose→confirm 人工确认
- MCP Server 暴露 48 个工具，支持 Streamable HTTP
- 全局语义搜索，每次 Create/Update 异步重嵌入实体内容

## 适用场景

- 把散落的 Markdown 规格文档收拢为可查询的结构化需求库
- 用自然语言对话生成需求与测试用例并人工确认落库
- 让 Claude Code/Codex 等编码代理通过 MCP 直接维护同一套 SDLC 数据
- 为系统设计生成并导出 4+1 视图的 Mermaid 图

## 场景标签

`语义搜索` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L13: It manages **Products, Features, Requirements, Test Cases, Defects, and UML/4+1-view system-design diagrams** as ty

## 星数曲线

```mermaid
xychart-beta
    title "phcp-tech/toolmaker-agent 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 91 --> 93
    line [92, 92]
```

2026-11-29 92 → 2026-12-28 92（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `ee26c14d4e24` · [字段定义](../../DATASET.md)*
