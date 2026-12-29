# pengpengyi92/dsh-quant

⭐ 83 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pengpengyi92/dsh-quant) · 个人维护

**面向 AI agent 的量化研究工具插件（59 个工具，dsh 生态）**

以 dsh 插件形式提供的量化研究工具包，包含 59 个 quant_* 工具，覆盖数据、Alpha、机器学习回测、风险、执行模拟六个领域，构成 PDAT→PET 端到端研究流水线。设计上以模型为主要调用方：工具 schema 注入系统提示词、输出采用等长 null 对齐与规范 JSON、全部函数并发安全。全库为 TypeScript、零运行时依赖、362 个源码测试；Python 数据源通过知识库与 subprocess 通道按需调用。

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

- 59 个 quant_* 工具，覆盖数据/Alpha/ML/风险/执行/生态六个领域
- 工具 schema 注入系统提示词，等长 null 对齐与规范 JSON 输出供模型按索引对齐
- 零运行时依赖的纯函数实现，带手工计算的基线测试
- 内置 17 通道数据知识库与仓库本地 SQLite 目录

## 适用场景

- 让 agent 调用工具完成行情获取、因子评估与回测
- 在 dsh harness 中注册量化工具并跑通 PDAT→PET 流水线
- 用 quant_option/quant_bond/quant_risk 计算期权希腊字母、债券指标与 VaR
- 生成 Markdown 研究报告并做组合压力测试

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L17: > **AI-native & DSH-native quant toolkit for every quant aspect** — 59 tools · 6 domains
> L47: dsh-quant's primary consumer is the **agent (the model), not the human** — a
> L66: - dsh-quant is a **dsh plugin** running inside the harness's Node runtime: same

## 星数曲线

```mermaid
xychart-beta
    title "pengpengyi92/dsh-quant 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 76 --> 84
    line [77, 78, 79, 80, 81, 82, 83, 83]
```

2026-11-30 77 → 2026-12-29 83（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c39a3d02a765` · [字段定义](../../DATASET.md)*
