# vladimirrott/tolerance-arena

⭐ 14 · Python · EUPL-1.2 · 推送 2026-12-04 · [GitHub](https://github.com/vladimirrott/tolerance-arena) · [官网](https://vladimirrott.github.io/tolerance-arena/) · 个人维护

**让 AI 提议位姿、CAD 内核算间隙公差的机制工具**

ToleranceArena 用于寻找运动机构破坏间隙（clearance）要求的位姿：语言模型作为受限的对抗方，通过类型化工具网关在固定预算内提议待测位姿；OCCT CAD 内核逐一测量，且只有内核输出的数值决定判定结果，因此每个判定都能在无模型、无 API key 的离线新进程中重放并得到一致结果。提供 CLI 命令（sweep/search/replay）与浏览器工作台（arena serve）、证据查看器与覆盖率图。为 Kiroween 2026 黑客松（Frankenstein 类别）构建，开发过程大量使用 Kiro IDE/CLI 并附 52 行使用日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | EUPL-1.2 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型只提议位姿，CAD 内核独立测量并唯一决定判定
- 每个判定可在无模型、无 key 的新进程中离线重放（replay: match）
- 提供 arena sweep/search/replay CLI 与浏览器工作台、3D 证据查看器
- 附 Kiro 使用日志（52 行）与对抗机制评估页

## 适用场景

- 检查运动机构在采样角度之外是否存在间隙违规位姿
- 用可离线重放的证据审计 AI 提议的测量结果
- 基于 STEP 装配文件做间隙搜索与验证

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L41: ToleranceArena finds the pose where a moving mechanism breaks its clearance. An AI adversary, a language model behi
> L9:  The model proposes poses. The kernel measures every one of them and alone writes the verdict, so anyone can replay 

## 星数曲线

```mermaid
xychart-beta
    title "vladimirrott/tolerance-arena 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-05 14 → 2026-12-07 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7b2e4011350a` · [字段定义](../../DATASET.md)*
