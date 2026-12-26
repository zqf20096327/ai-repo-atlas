# a1exsun/dsh-council

⭐ 161 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/a1exsun/dsh-council) · 个人维护

**DSH 多模型审议插件：独立作答、匿名互评、可审查的最终裁定**

DeepSeek Harness（dsh）的插件，实现多模型合议流程：2–8 个模型并行独立作答，1–8 个评审者对匿名答案做比对、排序与差距识别，再由一个 arbiter 汇总裁定出最终建议。各角色可分别选配模型并可复用，凭据走 DSH 已配置的 providers；结果包含置信说明、共识、分歧、盲点与平均排名，原始作答保留在 DSH 子会话中。单次运行涉及 4–17 个模型参与者，需 Node.js 22.19+/24 及 DSH Web 特定版本，当前需从仓库构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段合议：并行作答→匿名互评排序→仲裁裁定
- 结果可审查：置信说明、共识、分歧、盲点、平均排名
- 每个角色可独立选择模型，各参与者以全新上下文运行
- 英语与中文双语，跟随 DSH 语言设置

## 适用场景

- 对架构选型等技术问题让多个模型独立作答再互评取裁定
- 查看模型间的分歧与盲点以辅助人工决策
- 在 DSH Web 会话中用 /council 命令发起合议

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Multi-model deliberation inside DeepSeek Harness.
> L18:  2–8 models respond independently in parallel.
> L24:  One arbiter weighs the answers and reviews to produce a final recommendation.

## 星数曲线

```mermaid
xychart-beta
    title "a1exsun/dsh-council 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 157 --> 162
    line [158, 159, 160, 161, 161]
```

2026-11-27 158 → 2026-12-26 161（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `25be9819719c` · [字段定义](../../DATASET.md)*
