# davidkingzyb/SCAST

⭐ 40 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/davidkingzyb/SCAST) · [官网](https://davidkingzyb.github.io/SCAST/SCAST.html) · 个人维护 · 中文 README

**开发者代码可视化工具：代码转 UML/流程图并支持 AI 解析**

SCAST 是一个将代码转换为 UML 图和流程图的程序化工具。原理是用解析器把代码解析为 AST，做静态分析后用 Mermaid 和 D3 进行可视化。支持 csharp、javascript、python、typescript、c、cpp 等语言，并可通过 TreeSitter 扩展更多语言。提供在线试用和浏览器打开 HTML 两种使用方式，开发者可用 npm run server 部署到服务器，也可作为 MCP server 集成到 AI 客户端，提供 scast_analysis 与 scast_retriever 两个工具，后者支持基于关键词的 RAG 式检索。AI 解释部分需先安装 ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码解析为 AST 并生成 UML、AST 树、Mermaid 流程图等多种可视化图表
- 支持 6 种语言，经 TreeSitter 可扩展或自定义语言
- 可作为 MCP server 集成到 AI 客户端，提供 scast_analysis/scast_retriever 工具
- 基于关键词在 AST 树中检索类名、方法名、字段名的定义位置

## 适用场景

- 阅读陌生代码库时生成 UML 和流程图理解结构
- 在 AI 客户端中通过 MCP 对代码目录做静态分析与问答
- 按类名/方法名关键词检索源码定义位置

## 场景标签

 · 领域:开发者工具/代码分析

## 证据(README 行号)

> L9: 🔱SCAST is a programmatic tool that converts code into UML diagrams and flowcharts.
> L27: For Developers it can be deployed on servers using `npm run server`. Or use it as **MCP** server integrate it into 
> L59: #### Ollama AI

## 星数曲线

```mermaid
xychart-beta
    title "davidkingzyb/SCAST 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-12-04 40 → 2027-01-02 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b8837042eddb` · [字段定义](../../DATASET.md)*
