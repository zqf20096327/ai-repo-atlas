# FalkorDB/falkordb-browser

⭐ 139 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/FalkorDB/falkordb-browser) · [官网](https://www.falkordb.com/) · 组织维护

**FalkorDB 图数据库的浏览器端查询与可视化 UI**

面向 FalkorDB 图数据库的 Web 管理界面：连接数据库后可编写 Cypher 查询，以交互式 2D/3D 图形或表格查看结果，直接在画布上增删改节点与关系，并管理图、用户、角色与服务器配置。提供语法高亮、自动补全、查询历史、EXPLAIN/PROFILE 树状展示及 CSV 导入。AI 功能为可选项：自然语言转 Cypher 聊天、Fix with AI 与查询优化，可接 OpenAI、Groq、xAI、Ollama 或 LM Studio。可经 Docker、Kubernetes/Helm、桌面应用（Electron）或源码运行；源码方式要求 Node.js ≥24。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Cypher 编辑器：语法高亮、自动补全与查询历史
- 2D/3D 交互式图画布，支持就地编辑节点与关系
- 可选 AI 辅助：英文转 Cypher、Fix with AI、Optimize
- 支持 Docker、Kubernetes/Helm、Electron 桌面与 Nix 部署

## 适用场景

- 在浏览器中查询和浏览 FalkorDB 图数据
- 通过图形界面管理图数据库的用户与配置
- 导入 CSV 并执行 Cypher 批处理脚本
- 用自然语言生成 Cypher 查询（可选 AI）

## 场景标签

`知识图谱` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L20: FalkorDB Browser is the web interface for FalkorDB. Connect to a database, write Cypher,
> L37: - **AI assistance (optional).** Chat (English to Cypher), **Fix with AI** and **Optimize**, with

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/falkordb-browser 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-12-04 139 → 2027-01-02 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d7b0be20638e` · [字段定义](../../DATASET.md)*
