# FalkorDB/falkordb-browser

⭐ 139 · TypeScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/FalkorDB/falkordb-browser) · [官网](https://www.falkordb.com/) · 组织维护

**FalkorDB 图数据库的浏览器端可视化管理界面**

面向 FalkorDB 图数据库的 Web 管理界面：连接数据库后可编写 Cypher 查询、以 2D/3D 交互图或表格查看结果、在画布上直接增删改节点与关系、管理图与用户角色、通过 LOAD CSV 导入数据、查看 EXPLAIN/PROFILE 查询计划。AI 功能为可选项（自然语言转 Cypher、修复与优化查询），需自行配置 OpenAI、Groq、xAI、Ollama 或 LM Studio 模型。部署形态包括 Docker、Kubernetes/Helm、桌面应用与移动壳，源码运行需 Node.js 24+ 和一个 FalkorDB 实例。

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

- Cypher 编辑器：语法高亮、自动补全、内联诊断与查询历史
- 2D/3D 交互图画布，支持按标签筛选与样式设置，可就地编辑数据
- 可选 AI 辅助：English to Cypher、Fix with AI 与 Optimize，支持多家模型后端
- 支持 FalkorDB 4.x（C 引擎）与 6.x（Rust 引擎），兼容 Redis/Valkey 后端

## 适用场景

- 连接 FalkorDB 数据库，编写并可视化 Cypher 查询结果
- 在画布上直接创建、编辑、删除节点与关系
- 用自然语言生成 Cypher 查询并对查询做 AI 修复与优化
- 通过 Helm 在 Kubernetes 集群中部署图管理界面

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L20: FalkorDB Browser is the web interface for FalkorDB. Connect to a database, write Cypher,
> L37: - **AI assistance (optional).** Chat (English to Cypher), **Fix with AI** and **Optimize**, with

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/falkordb-browser 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-11-27 139 → 2026-12-26 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `5d470df1e228` · [字段定义](../../DATASET.md)*
