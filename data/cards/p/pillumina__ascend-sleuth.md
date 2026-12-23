# pillumina/ascend-sleuth

⭐ 30 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pillumina/ascend-sleuth) · [官网](https://pillumina.github.io/ascend-sleuth/) · 组织维护 · 中文 README

**面向昇腾 NPU 故障诊断的知识库，供 agent 按症状定位根因**

将昇腾 NPU 训练与推理故障经验整理为结构化知识库，按 Agent Skills 标准打包为 16 个 skill。使用时在支持该标准的 agent 中调用 /diagnose 等命令，agent 按症状路由、加载三层知识（症状映射→case 规则→原始定位记录）逐条验证，输出结论、证据链与修复建议；诊断全程写 trace，未命中进入深度排查或按版本拉源码分析。新知识经待审队列去重升格为 case，改动经 PR 人审。限制：不访问客户环境，修复建议由人应用，输出不对接通知链路。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层知识按需加载，控制进入 agent 上下文的量
- 16 个 skill 覆盖诊断、沉淀、维护与演进闭环
- 诊断写 trace，区分 case 错与执行错的误诊归因
- 一条脚本安装，支持 Agent Skills 标准的多家 agent

## 适用场景

- 昇腾 NPU 上训练 hang、精度发散时让 agent 按日志定位根因
- 把散落在笔记与聊天记录里的故障经验沉淀为可复用 case
- 团队内统一用知识库做新故障的排查与复盘

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3:  昇腾 NPU 训练与推理故障诊断知识库
> L14: ascend-sleuth 把这些经验整理成结构化知识库。遇到问题时，agent 按症状路由，查先验知识（官方文档与已沉淀事实）框定方向，再加载候选 case 逐条验证；未命中时继续深度排查，可按版本拉源码分析，最后输出定位结论与
> L18: skill 按 Agent Skills 标准打包，可在 pi、Claude Code、Codex、MiniMax Code、DeepSeek Harness（DSH）等支持该标准的 agent 中运行；推荐 DSH，面板加载见下

## 星数曲线

```mermaid
xychart-beta
    title "pillumina/ascend-sleuth 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 8 --> 32
    line [10, 11, 21, 25, 30]
```

2026-12-16 10 → 2026-12-23 30（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `115cc371ec87` · [字段定义](../../DATASET.md)*
