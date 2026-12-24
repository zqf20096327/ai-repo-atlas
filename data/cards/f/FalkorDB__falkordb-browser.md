# FalkorDB/falkordb-browser

⭐ 139 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/FalkorDB/falkordb-browser) · [官网](https://www.falkordb.com/) · 组织维护

**FalkorDB 图数据库的网页端查询与可视化管理界面**

面向 FalkorDB 图数据库的 Web 管理界面：连接数据库后可编写 Cypher 查询，结果以交互式 2D/3D 图或表格呈现，支持在画布上直接增删改节点与关系、查看 EXPLAIN/PROFILE 查询计划树、管理图与用户权限、导入 CSV。运行形态包括 Docker 镜像、Kubernetes/Helm、Electron 桌面应用与移动端 shell。可选的 AI 辅助功能（英文转 Cypher、修复与优化查询）需接入 OpenAI、Groq、xAI、Ollama 或 LM Studio 模型。支持 FalkorDB 4.x 与 6.x（Redis/Valkey 后端）。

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

- Cypher 编辑器：语法高亮、自动补全、诊断修复建议与查询历史
- 交互式图画布：2D/3D 浏览、按标签过滤与样式设置、原地编辑数据
- 可选 AI 辅助：自然语言转 Cypher、Fix with AI 与查询优化
- 多种部署形态：Docker、Helm/Kubernetes、桌面应用、移动 shell、Nix

## 适用场景

- 在浏览器中编写并可视化浏览 FalkorDB 图查询结果
- 通过界面管理图数据库的用户、角色与配置
- 用 AI 辅助把英文描述转成 Cypher 查询
- 通过 Helm 在生产集群部署图数据库管理界面

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L20: FalkorDB Browser is the web interface for FalkorDB. Connect to a database, write Cypher,
> L37: - **AI assistance (optional).** Chat (English to Cypher), **Fix with AI** and **Optimize**, with
> L22: server, all from one place. It runs as a Docker image, on Kubernetes, as a desktop app or

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/falkordb-browser 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 138 --> 140
    line [139, 139]
```

2026-11-25 139 → 2026-12-24 139（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `aeef569c3cfe` · [字段定义](../../DATASET.md)*
