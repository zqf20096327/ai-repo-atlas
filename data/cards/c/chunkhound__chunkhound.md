# chunkhound/chunkhound

⭐ 1,516 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/chunkhound/chunkhound) · [官网](https://chunkhound.ai) · 组织维护

**为编码 agent 提供本地代码语义索引与引用式研究**

本地运行的代码检索与研究工具：用 Tree-sitter 构建随工作树自动更新的持久索引，结合正则、符号感知与语义检索，通过 deep-research 管线生成追问并综合带引用的答案。索引与研究在本机执行，代码不外传；可从代码、Git 历史、网页与文档取证。支持 Python/JS/TS/Java/Go/Rust/C/C++ 等语言。正则搜索无需任何 API key；语义检索需 embedding 提供方，深度研究另需 LLM 提供方。以 CLI 提供，uv tool install 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动更新的本地持久索引，正则搜索无需 API key
- deep-research 管线生成追问并输出带引用的综合答案
- Git 历史研究支持 last-N/hash/tag/branch/range 查询
- MCP server 形式接入编辑器与 agent（主题标签声明）

## 适用场景

- 让编码 agent 在改动前自行调研仓库并获得引用证据
- 理解大型 PR 或 release 的行为变更以辅助评审
- 在安全敏感环境中做全本地化的代码检索
- 在大型单体仓库中追踪跨模块调用路径

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L21:  Ask the questions that matter. ChunkHound helps your agents find answers across code, project history, web pages, 
> L47: Coding agents are good at reasoning over context. They are not good at finding it across a changing repository. Chu
> L141: uv tool install chunkhound

## 星数曲线

```mermaid
xychart-beta
    title "chunkhound/chunkhound 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1460 --> 1521
    line [1465, 1467, 1469, 1468, 1469, 1470, 1471, 1472, 1474, 1475, 1476, 1477, 1478, 1495, 1502, 1504, 1511, 1515, 1516]
```

2026-12-03 1,465 → 2027-01-01 1,516（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `32d69dc9195c` · [字段定义](../../DATASET.md)*
