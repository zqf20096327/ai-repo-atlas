# CarlosVallejoRuiz/slurp

⭐ 49 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/CarlosVallejoRuiz/slurp) · 个人维护

**面向 AI 编程代理的知识图谱子图选取 CLI：按 token 预算输出最相关子图**

对知识图谱中的每个节点按查询打分，用贪心算法选出契合 token 预算的最高相关子图，并报告选取结果与理由；以 tiktoken（cl100k_base）计数，支持 --token-factor 换算其他模型的计数方式。提供 CLI、MCP 服务器（文件变更时自动重载图）与 PageRank/token 计数缓存，README 含基准测试、召回评估与延迟数据及复现脚本。依赖 Python 3.12+，可独立运行或配合 graphify 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按查询打分+贪心选择，在 token 预算内输出子图并给出选取说明
- MCP 服务器形式供编程代理调用，监控图文件 mtime 并自动重载
- PageRank 缓存、token 计数缓存与惰性最大堆，选取结果确定性
- 提供 benchmark/eval/latency 评测命令与复现脚本

## 适用场景

- 把代码库索引为知识图谱后，按预算向 LLM 提供相关上下文
- 为 MCP 客户端（如编程代理）提供受预算约束的图谱检索工具
- 对 large graph 输出做 token 成本控制与召回评估

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L14: A knowledge graph is a bowl of ramen — thousands of nodes tangled together. Your LLM doesn't need the whole bowl. S
> L29: the header reports scaled tokens. For the MCP server, set it in `.mcp.json`:
> L192: |Any project, fastest setup|`uv tool install slurp-graph`|

## 星数曲线

```mermaid
xychart-beta
    title "CarlosVallejoRuiz/slurp 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-16", "2026-12-23"]
    y-axis "stars" 46 --> 50
    line [47, 48, 49, 49]
```

2026-11-24 47 → 2026-12-23 49（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0394b2158c47` · [字段定义](../../DATASET.md)*
