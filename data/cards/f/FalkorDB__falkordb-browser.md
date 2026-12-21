# FalkorDB/falkordb-browser

⭐ 139 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/FalkorDB/falkordb-browser) · [官网](https://www.falkordb.com/) · 组织维护

**FalkorDB 图数据库的 Web 可视化与管理界面**

面向 FalkorDB 的浏览器端管理界面：连接数据库后可编写 Cypher 查询，以交互式 2D/3D 图或表格查看结果，并在画布上直接增删改节点与关系；支持查询计划树（EXPLAIN/PROFILE）、图导入导出、CSV 导入、用户与角色管理及 OpenAPI 文档。部署形态包括 Docker、Kubernetes/Helm、Electron 桌面应用与移动端 shell，支持 FalkorDB 4.x/6.x 与 Redis/Valkey 后端。AI 辅助（自然语言转 Cypher、修复、优化）为可选功能，需自行配置模型接入。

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

- Cypher 编辑器：语法高亮、自动补全、诊断修复与查询历史
- 交互式 2D/3D 图画布，支持画布上直接编辑节点与关系
- 可选 AI 辅助：自然语言转 Cypher、Fix with AI、Optimize
- Docker/Kubernetes(Helm)/桌面/移动多形态部署

## 适用场景

- 浏览和管理 FalkorDB 知识图谱数据
- 用自然语言生成 Cypher 查询图数据库
- 通过 Helm 在生产集群部署图数据库管理界面

## 场景标签

`知识图谱` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L20: FalkorDB Browser is the web interface for FalkorDB. Connect to a database, write Cypher,
> L37: - **AI assistance (optional).** Chat (English to Cypher), **Fix with AI** and **Optimize**, with

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/falkordb-browser 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-11-22 139 → 2026-12-21 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ad554ea37af7` · [字段定义](../../DATASET.md)*
