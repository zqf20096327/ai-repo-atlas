# open-PASO/openPASO

⭐ 33 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/open-PASO/openPASO) · [官网](https://open-paso.github.io/openPASO/) · 组织维护

**让 AI 模型运行九种有限元/多物理场求解器的 MCP 服务器**

openPASO（前身为 OASiS）是一个 MCP 服务器，将 scikit-fem、NGSolve、Kratos、FEniCSx、deal.II 等九个有限元与多物理场求解器统一接入 AI 模型：用户用自然语言描述物理问题，模型选择求解器、编写输入文件、运行并核验结果，另提供跨求解器耦合能力与整理好的求解器知识。提供 28 个工具，通过 Claude Code、Claude Desktop、Cursor 等 AI 应用连接，或用 OpenRouter key 直接调用模型。需 Python 3.10–3.13；项目处于活跃开发期，作者声明其尚年轻、接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 九个求解器统一通过 MCP 接入 AI 模型
- 自然语言描述物理问题，模型自动选求解器、写输入、运行并核验
- openpaso install 子命令检查并补装缺失求解器
- 支持在单一问题上耦合两个求解器

## 适用场景

- 让 Claude Desktop/Cursor 直接执行有限元仿真
- 用自然语言描述物理问题并获得核验过的计算结果
- 在同一问题上跨多个求解器做耦合计算

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L32: format and its own traps. openPASO puts **nine of them behind one door** and lets an AI model open
> L43: openpaso                         # starts the MCP server on stdio; Ctrl-C to stop
> L49: `openpaso` is the command your AI app's MCP configuration points at. Working from a checkout

## 星数曲线

```mermaid
xychart-beta
    title "open-PASO/openPASO 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-21"]
    y-axis "stars" 28 --> 34
    line [29, 30, 31, 32, 33, 33]
```

2026-11-22 29 → 2026-12-21 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0bed15ea7a29` · [字段定义](../../DATASET.md)*
