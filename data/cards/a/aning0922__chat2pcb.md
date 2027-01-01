# aning0922/chat2pcb

⭐ 37 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/aning0922/chat2pcb) · 个人维护 · 中文 README

**面向嘉立创EDA专业版的AI画板助手，从对话生成可编辑PCB**

Chat2PCB 让用户以自然语言描述电路，通过 Codex CLI、Claude Code 或 DeepSeek Harness 等 agent 客户端驱动 CLI，在离线规划阶段校验引脚映射与功耗预算，对受支持的低压设计生成原理图、布线双层 PCB 及 Gerber、NC 钻孔、BOM、贴片等制造文件，输出可在嘉立创 EDA 专业版中继续编辑的项目。完整布线依赖 Apple silicon Mac、嘉立创官方 CLI 与组件库及 Python CAM 依赖；不覆盖多层板、市电与电机功率电路，不代下单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言 brief → 原理图 → 双层 PCB → 制造文件（Gerber/NC 钻孔/BOM/贴片）
- 离线规划器先行校验：元件选型、引脚映射、功耗预算（plan.nodes 可人工核对）
- 通过 MCP stdio 接入其他客户端，jlc_eda_doctor 提供 37 个工具
- 生成结果可在嘉立创 EDA 专业版中继续编辑并复核 DRC

## 适用场景

- 用对话方式把板框、接口位置需求变成可打样的双层板
- 打样前离线核对引脚分配与功耗预算
- 用 agent 对既有嘉立创项目做原理图与 PCB 网表一致性检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16:  Give Codex, Claude Code or DeepSeek Harness your board dimensions and connector positions. Check the pins and powe
> L63: |Codex CLI|`./jlc-eda setup codex --apply`|`./jlc-eda start codex`|
> L75: For editor work, check that `jlc_eda_doctor` reports `0.12.0-alpha.3`, 37 tools and `editorConnected: true`. Other 

## 星数曲线

```mermaid
xychart-beta
    title "aning0922/chat2pcb 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 43
    line [10, 25, 30, 33, 40, 39, 38, 37, 36, 37, 37]
```

2026-12-18 10 → 2027-01-01 37（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `451ab3c8d230` · [字段定义](../../DATASET.md)*
