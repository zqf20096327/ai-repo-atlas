# FalkorDB/Auryn

⭐ 455 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/FalkorDB/Auryn) · [官网](https://falkordb.com/products/codegraph-auryn) · 组织维护

**把代码库构建为 FalkorDB 代码图谱供编码代理经 MCP 查询**

Auryn 将本地代码库解析为存放在 FalkorDB 中的代码图谱（函数、类型、表、端点及 CALLS/EXTENDS 等边），编码代理通过 MCP 工具遍历查询并引用文件行号。支持 16 种语言加 SQL/Oracle schema 自动检测，Python（Jedi）与 C#（Roslyn）提供深层语义分析，提交时增量重同步；搜索侧默认构建向量索引做语义检索。本地解析、无托管服务、无遥测；Windows/Intel macOS 需指向远程 FalkorDB 后端。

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

- MCP 服务器注册到检测到的代理，提供 locate/related/path_between 等查询工具
- 16 种语言统一节点/边模型，支持跨仓库与跨语言调用链追踪
- 提交/切分支时仅重解析变更文件的增量同步
- 读写工具仅发出只读 GRAPH.RO_QUERY，图谱保存在本地

## 适用场景

- 让编码代理回答谁调用这个函数、改动会影响哪些代码
- 追踪一个请求从 UI 到数据库的跨语言路径
- 在提交时增量刷新代码图谱保持答案时效

## 场景标签

`语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: Auryn turns any codebase into a queryable codegraph in FalkorDB.
> L37:     A -- MCP tools --> M[Auryn]
> L81: This asks for a FalkorDB backend, **local** (bundled server, starts on demand) or **remote** (host, port, credentia

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/Auryn 星数(近 14 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 343 --> 465
    line [353, 354, 385, 389, 396, 397, 400, 402, 403, 406, 445, 453, 455, 455]
```

2026-11-15 353 → 2026-12-08 455（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6a45a76406b7` · [字段定义](../../DATASET.md)*
