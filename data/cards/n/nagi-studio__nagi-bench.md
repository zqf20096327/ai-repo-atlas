# nagi-studio/nagi-bench

⭐ 92 · HTML · MIT · 推送 2026-12-15 · [GitHub](https://github.com/nagi-studio/nagi-bench) · [官网](http://bench.nagi.fun/) · 组织维护 · 中文 README

**LLM 测评案例集：同一提示词下对比不同 Agent 的产出**

NAGI STUDIO 维护的 LLM 测评案例仓库，定义了六个固定提示词案例（单文件 HTML、SVG、React 3D、JS 智能体对战等），要求各「模型 × Harness × 思考配额」组合逐字使用提示词、一次生成不返工，产出的可运行文件以 outputs/ 与 models/*.json 登记，经 CI 数据校验后汇入在线站点进行匿名盲评。排名采用 Bradley-Terry 评分，测试限定 Harness 开箱即用形态，禁止附加 skill/插件/MCP 以保证可比性。本仓库仅含案例定义与产出数据，站点源码在私有仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个固定提示词案例，含 3D 场景、SVG 绘制、智能体对战等类型
- 以 Agent = 模型 × Harness × 思考配额为测评单位，登记规范由 CI 自动校验
- Arena 盲评按 Bradley-Terry 评分排名，「都不好」单独计入双败
- 已登记上百个组合，覆盖 Anthropic、OpenAI、Google、DeepSeek 等厂商

## 适用场景

- 想对比不同模型在相同提示词下的前端生成产出
- 为某个模型+Harness 组合补充缺失案例的产出并提 PR
- 在社区榜单查看各 Agent 的匿名投票排名

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: NAGI STUDIO 的 LLM 测评案例集：把「模型 × Harness × 思考配额」组合放进同一道题，并排对比它们交出的可运行作品，再交给大家匿名盲评。
> L66: - **社区榜单**：投满 3 票后解锁，按 Bradley-Terry 评分排名（与 LMSYS Chatbot Arena 同思路），「都不好」单独计入双败。投票汇入全站众包数据，有 Turnstile 防刷。
> L70: > 模型只是权重，套上运行环境才成为一个能干活的智能体（Agent）。**本仓库的测评单位就是一个 Agent。**

## 星数曲线

```mermaid
xychart-beta
    title "nagi-studio/nagi-bench 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 77 --> 93
    line [78, 79, 80, 81, 83, 84, 85, 86, 88, 92, 92]
```

2026-11-19 78 → 2026-12-18 92（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `80aced5a2094` · [字段定义](../../DATASET.md)*
