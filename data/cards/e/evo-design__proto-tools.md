# evo-design/proto-tools

⭐ 149 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/evo-design/proto-tools) · [官网](https://proto.evodesign.org/docs/tools/introduction) · 组织维护

**给计算生物学与生物 AI 工具提供统一接口的 Python 基础设施层**

开源 Python 包（MIT），将结构预测、逆折叠、序列分析、基因注释、基因组打分等百余个生物 AI 工具纳入统一接口，单条 pip 命令安装。工具环境相互隔离、自动管理，支持依赖冲突工具并用；提供 GPU 设备管理与多卡并行扇出（ToolPool）。可作为独立 Python 库使用，也可通过官方托管 MCP 服务器供 Claude/ChatGPT 等 AI 助手调用；工具可本地运行或部署到 Modal 云端。部分工具（如 AlphaGenome、SpliceAI2）需先接受许可条款方可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 百余个生物 AI 工具的统一接口与单命令安装
- 隔离式工具环境管理，支持冲突依赖共存
- GPU 设备管理与 ToolPool 多卡并行扇出
- 托管 MCP 服务器，供 AI 助手发现并运行工具

## 适用场景

- 在 Python 中统一调用 AlphaFold、ESM 等结构预测与序列模型
- 把生物信息工具接入 Claude/ChatGPT 等 AI 助手工作流
- 通过 Modal 将模型部署到自有云端推理环境
- 多 GPU 服务器上并行批量运行预测任务

## 场景标签

 · 领域:生命科学/科研基础设施

## 证据(README 行号)

> L25: `proto-tools` is an open-source Python package that gives computational biology and biological AI tools a common in
> L27: Tool environments are isolated and managed automatically, so you can use tools with conflicting dependencies togeth
> L223: Our hosted MCP server lets Claude, ChatGPT, and other AI assistants find and run these tools for you. To set up, f

## 星数曲线

```mermaid
xychart-beta
    title "evo-design/proto-tools 星数(近 11 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 135 --> 150
    line [136, 142, 143, 142, 143, 144, 145, 146, 147, 149, 149]
```

2026-11-06 136 → 2026-12-06 149（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `aa132cb3fe64` · [字段定义](../../DATASET.md)*
