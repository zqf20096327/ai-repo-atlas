# synthetic-recon/pi-fusion

⭐ 59 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/synthetic-recon/pi-fusion) · [官网](https://www.npmjs.com/package/pi-fusion) · 个人维护

**pi 多模型评审扩展：多模型并行作答后由 judge 综合**

Pi 的 npm 扩展包：把当前提示并行发给用户已在 Pi 认证的多个模型组成评审团，再由 judge 模型按共识/矛盾/盲点等维度比对各家答案，最后由活动模型综合输出更完整的回答。支持 available/forced/off 三种会话模式、命名面板、独立 panel/judge 推理等级、可选只读或全量工具访问，并提供 /fusion-report 全量诊断报告。依赖 Node ≥ 22.19.0 与 Pi ≥ 1.0.0，面板调用会增加 token 消耗。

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

- 多模型并行作答 + judge 模型共识/矛盾/盲点分析
- available/forced/off 三种会话模式与命名面板
- 面板可选 readonly/all 工具，变更操作自动串行化
- /fusion-report 输出完整诊断报告与 token 用量

## 适用场景

- 架构选型等需要多视角权衡的技术决策
- 代码评审时获取多个模型的交叉意见
- 对比多个模型在特定问题上的分歧与盲点

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L14: **pi-fusion** sends your question to a panel of the models you're already logged into in Pi, then has a judge model
> L21: pi install npm:pi-fusion
> L24: Then run `/reload` if you already have a session open. (Requires Node ≥ 22.19.0 and Pi ≥ 1.0.0.)

## 星数曲线

```mermaid
xychart-beta
    title "synthetic-recon/pi-fusion 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 55 --> 60
    line [56, 57, 58, 59, 59]
```

2026-12-03 56 → 2027-01-01 59（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c9d2124b6086` · [字段定义](../../DATASET.md)*
