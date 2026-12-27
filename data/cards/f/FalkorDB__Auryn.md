# FalkorDB/Auryn

⭐ 485 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**把代码库构建为 FalkorDB 代码图谱，供编码 agent 通过 MCP 查询**

Auryn 将任意代码库解析为存放在 FalkorDB 中的代码图谱，节点覆盖函数、类型、表与端点，边包含 CALLS/EXTENDS/READS/WRITES 等关系。编码 agent 通过 MCP 工具（locate、related、path_between、run_cypher 等）遍历图谱，回答带文件与行号引用；支持增量重同步、语义向量搜索与跨仓库引用，覆盖 18 种语言加 SQL。解析在本地运行，图谱数据保存在本机或用户自建的服务器。通过 pip 安装，`auryn install` 可向检测到的 agent 注册 MCP 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器向 Claude Code、Codex、Cursor 等 agent 注册，供其查询代码图谱
- 调用关系、变更影响、端点到表的路径查询均带文件与行号引用
- 18 种语言统一节点/边模型，单条查询可跨语言追踪
- 增量重同步只重解析变更文件；测试影响分析可选出 diff 所需测试

## 适用场景

- 让编码 agent 回答'谁调用了这个函数'、'改动会影响什么'这类结构问题
- 跨仓库、跨语言追踪一次请求从 UI 到数据库的完整路径
- 在提交时增量更新图谱并只运行 diff 所需的测试

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L38:     A -- MCP tools --> M[Auryn]
> L45: 3. **Query.** Your agent traverses it through MCP and cites file and line for every claim.
> L82: This asks for a FalkorDB backend, **local** (bundled server, starts on demand) or **remote** (host, port, credentia

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 394 --> 493
    line [402, 403, 406, 445, 453, 455, 463, 468, 470, 474, 475, 477, 478, 480, 482, 483, 484, 485, 485]
```

2026-11-28 402 → 2026-12-27 485（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d785fb1cdc50` · [字段定义](../../DATASET.md)*
