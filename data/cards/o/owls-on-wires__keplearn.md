# owls-on-wires/keplearn

⭐ 149 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/owls-on-wires/keplearn) · 个人维护

**给科研与数据工作者的秒级符号回归 CLI 工具**

用 Rust 编写的符号回归命令行工具，发布为单一静态二进制。读取 TSV/CSV 表格，搜索联系各数值列的紧凑解析式，输出 law 或 no law found 的判定及拟合信息，常量可吸附到 pi/e/SI 常数。默认输出固定 schema 的 JSON 对象（keplearn.result.v3），也支持 --format summary 的人类可读输出；提供 --timeout、--max-memory、--sample 等预算控制。作为 SRBench 方法收录，macOS/Windows/Linux 提供预编译包，不接受 pull request。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一静态二进制，覆盖 macOS（Apple Silicon/Intel）、Windows、Linux
- 固定 JSON schema（keplearn.result.v3）与 verdict 字段，同一输入产出相同字节
- law/no law found 双判定，附拟合误差与数据精度说明
- 支持 --timeout/--max-memory 预算限制与 --top-k/--sample 选项

## 适用场景

- 从实验测量数据中找出解析形式的经验定律
- 为物理/化学数据表回归出可读公式（如 a**(3/2)）
- 在脚本或 agent 流水线中以 JSON 输出消费回归结果
- 在 SRBench 基准语境下对比符号回归方法

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5:  Symbolic regression in seconds.
> L19: Keplearn is named after Johannes Kepler, who deduced his laws of planetary motion by studying tables of astronomica
> L36: |**Built for agents**|One JSON object per call with a fixed schema (`keplearn.result.v3`) and a `verdict` field, th

## 星数曲线

```mermaid
xychart-beta
    title "owls-on-wires/keplearn 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 147 --> 150
    line [148, 149, 149]
```

2026-12-24 148 → 2027-01-02 149（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2907844a46e2` · [字段定义](../../DATASET.md)*
