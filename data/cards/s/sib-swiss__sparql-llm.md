# sib-swiss/sparql-llm

⭐ 140 · Jupyter Notebook · MIT · 推送 2026-12-08 · [GitHub](https://github.com/sib-swiss/sparql-llm) · [官网](https://chat.expasy.org) · 组织维护

**帮助 LLM 生成 SPARQL 查询的聊天系统、MCP 服务器与 Python 组件库**

由 SIB 维护的项目，提供三部分：部署于 expasy.org/chat 的聊天 Web 服务、暴露工具的 MCP 服务器、以 sparql-llm 名称发布的 pip 可复用组件。通过从 SPARQL endpoint 提取元数据构建 RAG，并对生成的联邦 SPARQL 查询做 VoID 校验。要求目标 endpoint 以 VoID 提供查询示例等元数据。MCP 服务器提供文档检索、类模式检索、查询执行及多个生物数据交互式查看工具（UniProt、Bgee、OMA、SwissLipids、Cellosaurus 等）。需 Python >=3.11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 SPARQL endpoint 提取元数据的加载器，输出 JSON 可接入自定义向量库
- 针对 VoID 描述自动解析并校验联邦 SPARQL 查询
- MCP 服务器提供检索、查询执行与多个交互式生物数据查看工具
- pip 包 sparql-llm，支持 uvx 启动 stdio 服务器

## 适用场景

- 让支持 MCP 的客户端直接查询 SIB 生物数据库的 SPARQL endpoint
- 为一组 SPARQL endpoint 部署知识图谱问答聊天服务
- 为 SPARQL 生成流程集成元数据加载与查询校验组件

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L7: This project provides tools to enhance the capabilities of Large Language Models (LLMs) in generating SPARQL queries
> L11: - **reusable components** published as the **`sparql-llm`** pip package
> L30: - **MCP server** with tools to help LLM write SPARQL queries for a set of endpoints

## 星数曲线

```mermaid
xychart-beta
    title "sib-swiss/sparql-llm 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 133 --> 141
    line [135, 134, 135, 136, 137, 138, 139, 140, 140]
```

2026-11-20 135 → 2026-12-19 140（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `915a764aadc0` · [字段定义](../../DATASET.md)*
