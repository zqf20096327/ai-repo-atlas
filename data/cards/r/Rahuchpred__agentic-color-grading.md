# Rahuchpred/agentic-color-grading

⭐ 30 · Python · 推送 2026-11-30 · [GitHub](https://github.com/Rahuchpred/agentic-color-grading) · 个人维护

**AI Agent 在 DaVinci Resolve 中为你的素材自动调色**

以 Claude Code skill 形式分发的调色工具包：Agent 从 YouTube 教程学习创作者的调色风格，在 DaVinci Resolve 中以可编辑节点（10 个真实节点，非 LUT）应用到用户素材，逐条调整并导出 ProRes。附带 Gaku Lange 电影感 iPhone Apple Log 调色，以及不依赖 DaVinci、纯代码实现的本地调色应用（含滑块与 4K 导出）。需自备 DaVinci Resolve、Claude Code 与 log 素材；关键 LUT 为付费产品不含在内，缺失时结果有明显偏差。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以真实 DaVinci 节点而非 LUT 应用调色，节点可编辑
- 支持一条命令批量导入、调色、匹配并导出一批素材
- 提供纯代码版本的本地调色应用，可不使用 DaVinci 与屏幕控制
- 含 METHODOLOGY.md 方法论，用于复制其他创作者的调色风格

## 适用场景

- 让 Claude 按某创作者的风格给自己的 iPhone log 素材调色
- 一次处理整批拍摄素材并批量导出
- 不用 DaVinci、通过本地代码应用同一调色风格

## 场景标签

`GUI 自动化` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L3: Agentic color grading with Claude Code and DaVinci Resolve. An AI agent learns a creator's color grade from a YouTub
> L11: - **Ask Claude.** Install the skill and say "grade my clips in the Gaku style". Claude applies the finished 10-node

## 星数曲线

```mermaid
xychart-beta
    title "Rahuchpred/agentic-color-grading 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-25"]
    y-axis "stars" 14 --> 31
    line [15, 20, 21, 22, 23, 26, 27, 28, 29, 30, 30]
```

2026-12-02 15 → 2026-12-25 30（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ee855abbc5f0` · [字段定义](../../DATASET.md)*
