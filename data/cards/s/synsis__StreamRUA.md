# synsis/StreamRUA

⭐ 19 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/synsis/StreamRUA) · 组织维护

**面向机器人操作的全双工流式 Agent 框架**

基于 FlashRUA 与流式 Computer-Use Agent（Freefall / OpenAI Skydive）构建的机器人使用代理（RUA）框架：将 SSE 换行流式指令（typed DSL 行）即时下发执行，提交时对照实时 3D 感知校验，支持静默 JIT 3D 位姿重绑定、流中途抢占与人工接管，并记录六类逐动作时钟。在 LIBERO、LIBERO-PRO、RoboSuite 1.5、RoboDojo 与 Isaac Sim 5.1 仿真器中运行，零特权状态、零策略再训练。以 Python 包形式提供，含论文 LaTeX 源码与基准结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐行 SSE Robot DSL 流式下发（Line-1 121.9 ms）与提交时 3D 证据契约校验
- 静默 JIT 3D 位姿重绑定（≤3.5 cm 漂移吸收，零规划器唤醒）
- 流中途 epoch 抢占、人工接管与 open 释放门控（hold_grasp）
- 六类逐动作时钟（obs/stream/disp/phys_resp/exec/fb）记录 TTFM

## 适用场景

- 在 LIBERO / RoboSuite / RoboDojo 仿真中运行实时机器人操作任务
- 研究流式 LLM 指令下发与 3D 感知校验结合的机器人控制
- 需要动态扰动与人工接管场景下的低延迟机器人 Agent 实验
- 复现论文中的 187 条基准 episode 与消融实验

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # StreamRUA: Full-Duplex Streaming Robot-Use Agents
> L18: All 187 canonical StreamRUA episodes (`80` LIBERO-PRO + `40` Standard LIBERO + `25` RoboSuite 1.5 + `42` RoboDojo, 
> L121: ## Quickstart

## 星数曲线

```mermaid
xychart-beta
    title "synsis/StreamRUA 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 13 --> 20
    line [14, 16, 19, 19]
```

2026-12-18 14 → 2026-12-21 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `56d6c8874d00` · [字段定义](../../DATASET.md)*
