# paulilaaso/luova

⭐ 16 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/paulilaaso/luova) · 个人维护

**面向设计/前端开发者的本地 AI 无限画布，生成 React 代码**

一个在本地运行的无限视觉画布应用，用 AI 生成和编辑 React + Tailwind + Next.js 组件，覆盖应用、网站、幻灯片与交互组件的设计与构建。核心机制：本地优先的 AI 集成（LM Studio/Ollama 端点），另有 ChatGPT 订阅与 OpenAI/Anthropic/Google/OpenRouter API 通道，以及 MCP 协议让 IDE/Agent 操控画布；画布上手绘线框可转为组件，画布内容可导出为结构化 Next.js 项目 ZIP。需 Node.js ≥22，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 线框绘制转 React/Tailwind 组件，画布内容导出 Next.js 项目
- 本地 LLM 端点运行，可完全离线使用
- MCP 服务器接口，支持 Cursor/Claude Code 等客户端操控画布
- 43 个主题预设与 OKLCH 设计系统 token 生成

## 适用场景

- 在画布上从手绘线框生成可部署的前端组件
- 本地离线环境下免 API 费用做 AI 辅助 UI 设计
- 把画布原型直接导出为 Next.js 工程继续开发
- 让 IDE 中的 AI Agent 通过 MCP 操控设计画布

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Luova is an open-source infinite visual canvas that lets you design and build apps, websites, slides, and interactiv
> L9: - Local-first AI with optional frontier providers supported, free and works fully offline
> L101: |**Local LLM Integration**|Free|Prompt local AI models through servers like LM Studio or Ollama.|

## 星数曲线

```mermaid
xychart-beta
    title "paulilaaso/luova 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-23"]
    y-axis "stars" 2 --> 17
    line [3, 4, 11, 14, 15, 16, 16]
```

2026-12-07 3 → 2026-12-23 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a2560bc4c868` · [字段定义](../../DATASET.md)*
