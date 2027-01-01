# FalkorDB/falkordb-browser

⭐ 139 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/FalkorDB/falkordb-browser) · [官网](https://www.falkordb.com/) · 组织维护

**FalkorDB 图数据库的浏览器端查询、可视化与管理界面**

FalkorDB 的官方 Web 界面：连接数据库后可编写 Cypher 查询，结果以交互式 2D/3D 图或表格呈现，支持在画布上直接增删改节点与关系、管理图与用户角色、通过 LOAD CSV 导入数据、读取 EXPLAIN/PROFILE 查询计划。支持 FalkorDB 4.x 与 6.x（Redis/Valkey 后端）。AI 功能为可选项：英文转 Cypher 对话、Fix with AI 与 Optimize。提供 Docker、Kubernetes/Helm、桌面应用（Electron）、移动端壳与源码运行等多种部署方式，源码运行需 Node.js 24+。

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

- Cypher 编辑器：语法高亮、自动补全、诊断与查询历史
- 交互式 2D/3D 图画布，支持按标签过滤与样式设置
- 画布上直接创建/编辑/删除节点与关系
- 可选 AI 辅助：英文转 Cypher、Fix with AI、Optimize

## 适用场景

- 在浏览器中查询并可视化 FalkorDB 图数据
- 通过界面管理图的导入导出与用户权限
- 生产环境用 Helm 部署浏览器到 Kubernetes 集群
- 用 AI 对话把英文转成 Cypher 查询

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L20: FalkorDB Browser is the web interface for FalkorDB. Connect to a database, write Cypher,
> L37: - **AI assistance (optional).** Chat (English to Cypher), **Fix with AI** and **Optimize**, with
> L48: FalkorDB Browser supports FalkorDB 4.x (C engine) and 6.x (Rust engine), on Redis or

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/falkordb-browser 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-12-03 139 → 2027-01-01 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2a1d35def7bc` · [字段定义](../../DATASET.md)*
