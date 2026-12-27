# FalkorDB/falkordb-browser

⭐ 139 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/FalkorDB/falkordb-browser) · [官网](https://www.falkordb.com/) · 组织维护

**FalkorDB 图数据库的浏览器端可视化与管理界面**

FalkorDB 的 Web 界面：连接数据库后可编写 Cypher 查询，结果以交互式 2D/3D 图或表格呈现，支持在画布上直接增删改节点与关系，并提供图管理（创建/复制/导出/导入 CSV）、用户与角色管理、查询计划树读取等功能。可选启用 AI 辅助：自然语言转 Cypher 聊天、Fix with AI 与 Optimize，可接入 OpenAI、Groq、xAI、Ollama 或 LM Studio 模型。部署方式包括 Docker、Kubernetes Helm、桌面应用、移动端壳与源码构建（需 Node.js ≥ 24）。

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
- 交互式 2D/3D 图画布，可在画布上直接编辑节点与关系
- 可选 AI 辅助（英文转 Cypher、Fix with AI、Optimize），支持 OpenAI/Groq/xAI/Ollama/LM Studio
- 支持 FalkorDB 4.x 与 6.x，兼容 Redis 或 Valkey 后端

## 适用场景

- 在浏览器中查询和可视化 FalkorDB 图数据
- 通过界面管理图数据库的用户、配置与数据导入
- 用自然语言生成 Cypher 查询图数据

## 场景标签

`知识图谱` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L20: FalkorDB Browser is the web interface for FalkorDB. Connect to a database, write Cypher,
> L37: - **AI assistance (optional).** Chat (English to Cypher), **Fix with AI** and **Optimize**, with
> L38:  OpenAI, Groq, xAI, Ollama or LM Studio models.

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/falkordb-browser 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-11-28 139 → 2026-12-27 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6d706e310d7c` · [字段定义](../../DATASET.md)*
