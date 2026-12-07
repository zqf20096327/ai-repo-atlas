# evo-design/proto-tools

⭐ 149 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/evo-design/proto-tools) · [官网](https://proto.evodesign.org/docs/tools/introduction) · 组织维护

**为计算生物学与生物 AI 工具提供统一接口的 Python 基础设施层**

开源 Python 包，将结构预测、逆折叠、序列分析、基因注释、构象动力学、基因组打分等多类生物工具纳入统一接口，一次 pip install 即可调用。工具环境自动隔离以支持冲突依赖共存，提供设备管理、GPU fan-out 并行、跨调用模型保温、共享权重缓存等机制；可作为独立 Python 库使用，也可通过托管 MCP 服务器供 Claude/ChatGPT 等 AI 助手调用，工具可本地运行或部署到 Modal。部分工具（如 AlphaGenome、SpliceAI2）需先接受许可才能使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一接口聚合 14 类工具（结构预测、逆折叠、序列比对、基因组打分等）
- 工具环境自动隔离，支持冲突依赖共存
- 设备管理与 ToolPool 跨 GPU 并行执行，支持 Modal 远程运行
- 托管 MCP 服务器供 Claude、ChatGPT 等 AI 助手发现并运行工具

## 适用场景

- 用统一 Python API 调用 AlphaFold、ESM 等结构预测与序列模型
- 在多 GPU 环境下并行批量运行生物工具
- 通过 MCP 让 AI 助手代为查找和执行生物信息学工具
- 在 Modal 上部署远程推理避免本地 GPU 不足

## 场景标签

 · 领域:生命科学/生成式生物学基础设施

## 证据(README 行号)

> L35: `proto-tools` is an open-source Python package that gives computational biology and biological AI tools a common in
> L37: Tool environments are isolated and managed automatically, so you can use tools with conflicting dependencies togeth
> L226: Our hosted MCP server lets Claude, ChatGPT, and other AI assistants find and run these tools for you. To set up, f

## 星数曲线

```mermaid
xychart-beta
    title "evo-design/proto-tools 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-19", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 135 --> 150
    line [136, 142, 143, 142, 143, 144, 145, 146, 147, 149, 149]
```

2026-11-07 136 → 2026-12-07 149（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `afe6bb761a8d` · [字段定义](../../DATASET.md)*
