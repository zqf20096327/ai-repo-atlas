# HUNT-001/ai-chip-design-platform

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/HUNT-001/ai-chip-design-platform) · 个人维护

**面向芯片开发者的多智能体 RISC-V RTL 验证与测试生成框架**

AVA 是一个 RISC-V RTL 验证流水线：输入 RTL 后运行语义分析、生成测试平台、对照 Spike ISS 黄金模型逐指令比对 commit log、分析覆盖率并针对未覆盖路径生成新测试，共 12 个 pipeline agent 加 66 个 AGENT_H 模块。核心循环为纯 Python，无需 EDA 工具链即可运行；Verilator、Spike ISS、Yosys/SymbiYosys、RISC-V GCC 为可选接入，工具缺失时 agent 报告未运行而非静默降级。验证裁决以进程退出码表达，可被 CI 门控。其下的 VOE 研究线用预注册、只追加账本与可复验 witness 追踪验证 agent 结论的可信度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 pipeline agent 与 66 个 AGENT_H 模块组成验证流水线
- 核心循环纯 Python，无需 EDA 工具链即可运行
- Verilator/Spike/Yosys/SymbiYosys/RISC-V GCC 可选接入以解锁特定 agent
- 验证结果以退出码表达（completed/failed/incomplete），可直接被 CI 门控

## 适用场景

- 对 RISC-V 核心做 RTL 与 Spike ISS 的逐指令 tandem 比对验证
- 无 EDA 工具链环境下运行纯 Python 验证流程
- 在 CI 中以退出码门控硬件验证结果
- 研究验证 agent 报告的可信度与 witness 核验

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A multi-agent RISC-V RTL verification platform, and a research track studying whether verification agents can be t
> L61: **AVA** is a verification pipeline. Give it RTL and it runs semantic analysis,
> L90: |**Runs without EDA tools**|Yes — core loop and most agents are pure Python|

## 星数曲线

```mermaid
xychart-beta
    title "HUNT-001/ai-chip-design-platform 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 18
    line [13, 15, 16, 17, 17]
```

2026-12-03 13 → 2027-01-01 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `44fa69bac250` · [字段定义](../../DATASET.md)*
