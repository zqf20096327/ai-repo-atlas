# evo-design/proto-tools

⭐ 149 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/evo-design/proto-tools) · [官网](https://proto.evodesign.org/docs/tools/introduction) · 组织维护

**生成生物学工具的统一 Python 接口层：pip 即装即用**

开源 Python 包，为计算生物学与生物 AI 工具提供统一接口，覆盖语言模型、结构预测、逆折叠、序列分析、基因注释、构象动力学、基因组评分等类别（含 AlphaFold2/3、ESM2、Protenix、Boltz2、Blast、MAFFT 等 100+ 工具）。工具环境自动隔离以兼容冲突依赖，提供设备管理与 GPU fan-out 并行执行；可作独立库使用，也可通过托管 MCP 服务器由 Claude、ChatGPT 等 AI 助手调用；支持本地运行或 Modal 云端执行。MIT 许可，受 Stanford 与 Arc Institute 支持。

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

- 统一接口聚合 100+ 生物学工具，单条 pip install 可用
- 工具环境自动隔离，支持冲突依赖共存
- GPU 设备管理与 ToolPool 跨 GPU 并行 fan-out
- 托管 MCP 服务器供 Claude/ChatGPT 等 AI 助手调用工具

## 适用场景

- 在 Python 中统一调用结构预测与序列设计工具
- 通过 AI 助手以自然语言运行生物信息学工具
- 多 GPU 并行批量执行预测任务
- 用 Modal 部署自有云端推理工作区

## 场景标签

 · 领域:生物信息学/生成生物学基础设施

## 证据(README 行号)

> L26: `proto-tools` is an open-source Python package that gives computational biology and biological AI tools a common in
> L28: Tool environments are isolated and managed automatically, so you can use tools with conflicting dependencies togeth
> L98: Our hosted MCP server lets Claude, ChatGPT, and other AI assistants find and run these tools for you. To set up, fo

## 星数曲线

```mermaid
xychart-beta
    title "evo-design/proto-tools 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2027-01-01"]
    y-axis "stars" 144 --> 150
    line [145, 146, 147, 149, 149]
```

2026-12-02 145 → 2027-01-01 149（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6457ee2a629f` · [字段定义](../../DATASET.md)*
