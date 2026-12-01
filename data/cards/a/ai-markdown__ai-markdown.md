# ai-markdown/ai-markdown

⭐ 170 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/ai-markdown/ai-markdown) · [官网](https://ai-markdown.github.io/) · 组织维护

**面向 AI 应用的流式 Markdown 渲染库（React/Vue）**

npm 分发的多包 Markdown 渲染库，为 AI 对话输出场景提供增量流式渲染：引擎对追加输入复用已验证前缀以减少重复解析，React 适配器按块缓存未变化的渲染元素。解析层支持 GFM、KaTeX 数学公式（含货币符号与括号定界符预处理）、CJK 感知解析与可选盘古间距、跨 chunk 的脚注与链接定义共享。包含 core/engine 共享层与 React、Vue、Mantine 集成包，要求 React 19 或 Vue 3.5，不支持 React Native。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 增量流式解析：追加输入复用已验证前缀，否则全量解析
- KaTeX 数学公式渲染与模型产出的常见定界符预处理
- CJK 感知强调/删除线解析及可选盘古中西文间距
- AIMarkdownDocuments 跨 chunk 共享脚注与引用定义

## 适用场景

- 在 AI 聊天界面中流式渲染模型返回的 Markdown 回答
- 渲染包含 LaTeX 公式与表格的 LLM 输出
- 中文场景下正确渲染强调语法并优化中西文间距
- 分块接收的聊天消息间共享脚注与链接引用

## 场景标签

 · 领域:前端组件库/AI 应用 UI

## 证据(README 行号)

> L17: > React and Vue Markdown rendering for AI responses: GFM, KaTeX math, CJK-aware parsing, incremental streaming, and
> L27: - **Accumulated streaming input.** Pass the complete current Markdown string to one component. The engine reuses a 
> L45: |**CJK-friendly**|CJK-aware emphasis and strikethrough parsing, source newlines rendered as breaks, plus optional p

## 星数曲线

```mermaid
xychart-beta
    title "ai-markdown/ai-markdown 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 168 --> 171
    line [169, 170, 169, 170, 170]
```

2026-10-29 169 → 2026-12-01 170（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `fe90a10f7afc` · [字段定义](../../DATASET.md)*
