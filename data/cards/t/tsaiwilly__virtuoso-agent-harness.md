# tsaiwilly/virtuoso-agent-harness

⭐ 3 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tsaiwilly/virtuoso-agent-harness) · [官网](https://tsaiwilly.github.io/virtuoso-agent-harness/) · 个人维护 · 中文 README

**给模拟 IC 设计者的 AI agent 技能：驱动 Virtuoso/Spectre 完成尺寸计算与签核**

六组 SKILL.md 格式的 agent 技能，让 Claude Code、OpenCode、Codex 或本地 LLM 按四步流程操作 Cadence Virtuoso 与 Spectre：查阅服务器上的 PDK 文档、用 gm/ID 查表在本地 Python 计算、构建原理图并跑至少 17 个 PVT corner 与 Monte Carlo、经 spec_check.py 与 21 个证据门签核。含 98 份知识卡、30 个脚本（仅标准库）、design_state.md 进度持久化与 SSH 桥接；面向已有 Virtuoso、Spectre 和 PDK 的模拟/混合信号/SerDes 设计师，不含 PDK 或 Cadence 软件。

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

- 四步流程：查文档、查表计算、建模仿真、证据签核（21 证据门，17+ PVT corner）
- gm/ID 尺寸来自用户自身 PDK 构建的查表，公式在 Python 中运行
- design_state.md 保存进度，可跨会话/跨模型继续
- 本地 MCP 服务器暴露 13 个离线工具，数学在本地、仿真在远端 Spectre

## 适用场景

- 用自然语言让 agent 设计两级 OTA 并跑完 17-corner 签核
- 让 agent 读取陌生网表并输出层级与镜像比分析
- 捕获 AI 回读仿真结果时的静默错误（如相位裕度差 180°）
- 在 Windows PC 用本地 LLM 经 SSH 驱动 Linux 服务器上的 Virtuoso

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L17: **AI agent skills for Cadence Virtuoso & Spectre.**
> L27: Six folders of agent skills: knowledge cards, offline calculators and safe Virtuoso wrappers. Install them where yo
> L34: **Who it is for:** analog, mixed-signal and SerDes designers who already have Virtuoso, Spectre and a PDK, and want
> L36: **What it is not:** it is not a Cadence product, it includes no PDK or Cadence software, and it does not take desig

## 星数曲线

```mermaid
xychart-beta
    title "tsaiwilly/virtuoso-agent-harness 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0fd260db0805` · [字段定义](../../DATASET.md)*
