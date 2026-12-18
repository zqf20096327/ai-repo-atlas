# WenyiWU0111/RSIGame

⭐ 182 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/WenyiWU0111/RSIGame) · [官网](https://huggingface.co/spaces/RSIGame/rsigame-page) · 个人维护 · 中文 README

**给研究者的代理式游戏开发框架：自迭代改进生成的游戏**

以「探索-诊断-编辑-验证」内循环加全局质量监控外循环组织的自主游戏开发框架：代理运行可执行游戏收集日志、截图等证据，定位改进目标并修订代码，独立代理回放验证改动，外循环保留最佳检查点并在连续饱和时停止或接受高层引导开启新阶段。支持 Godot 与 Phaser 两类引擎，提供 GameCraft-Bench 回放评分、令牌成本记账，并包含将开发经验内化到生成模型的训练管线。需 Linux/macOS、模型 API key 及 Godot、Node 等依赖，面向复现论文实验的游戏生成研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内循环四阶段：探索、诊断、编辑、验证，逐轮改进可执行游戏
- 外循环全局质量监控：保留最佳检查点，检测饱和与回归
- 回环代理统计全部模型调用的 token 与成本明细
- 提供经验内化训练管线与数据构建脚本，可复现论文结果

## 适用场景

- 复现论文中 140 个 GameCraft-Bench 任务的游戏改进实验
- 让代理在固定预算内多轮迭代改进已生成的 Godot/Phaser 游戏
- 用评分脚本按 GameCraft-Bench 规则对生成的游戏打分
- 从回放记录构建监督语料并训练生成模型

## 场景标签

`编码 Agent` `模型评测` `微调` · 领域:编码与开发

## 证据(README 行号)

> L40: >We introduce **RSIGame**, an autonomous agentic game development framework with recursive self-improvement. **RSIG
> L91: pip install -e .
> L196: Both engines are scored by the same GameCraft-Bench rubric,

## 星数曲线

```mermaid
xychart-beta
    title "WenyiWU0111/RSIGame 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 172 --> 183
    line [173, 174, 175, 177, 179, 180, 181, 182, 181, 182, 182]
```

2026-11-19 173 → 2026-12-18 182（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c5523cd68c96` · [字段定义](../../DATASET.md)*
