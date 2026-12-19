# xieyulai/steer

⭐ 30 · Python · Apache-2.0 · 推送 2026-11-18 · [GitHub](https://github.com/xieyulai/steer) · [官网](https://github.com/xieyulai/steer) · 个人维护 · 中文 README

**给研究者用 agent 自主改代码跑实验的证据治理框架**

AI4R 实验框架：接入已有训练项目，冻结任务、评分器与证据作为只读契约，让 agent 在可写 workspace 中修改实现并多轮搜索训练。核心机制为五步循环——原始评分→冻结契约→下界与公开对照→自主/手动搜索→审计后由人决定保留。提供 17 个 skills，需在 Cursor 或 Claude Code 中调用。要求 Unix shell、Python 3.10+ 与 Poetry；审计与健康检查不进入记分板，结果由人裁决。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结契约治理：agent 可改实现，不可改任务/官方测试/记分板
- 五步循环含下界与公开对照双标尺及离板审计（复现、多种子、消融）
- 17 个 skills 链接至 Cursor 与 Claude Code 调用
- 健康检查检测契约/工作区破坏与模板版本一致性

## 适用场景

- 让 agent 在已有训练仓库上自主多轮搜索并受治理约束
- 对 agent 找到的最优结果做多种子复现与消融审计
- 多实验设定分别追踪分数，避免混入单一排行榜

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L3:  STEER (Steerable and Traceable autonomous Experimentation for Evidence-governed AI Research) is an AI4R (AI for Res
> L4:  You freeze the task, the scorer and the evidence. The agent may change the implementation, not the exam. Install it
> L30: Five steps: score the source repo → onboard so the task and evaluator freeze as a contract → set a naive lower boun

## 星数曲线

```mermaid
xychart-beta
    title "xieyulai/steer 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-16", "2026-12-19"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-20 28 → 2026-12-19 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6cff63ca272a` · [字段定义](../../DATASET.md)*
