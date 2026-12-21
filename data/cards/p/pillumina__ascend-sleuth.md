# pillumina/ascend-sleuth

⭐ 21 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/pillumina/ascend-sleuth) · [官网](https://pillumina.github.io/ascend-sleuth/) · 组织维护 · 中文 README

**面向昇腾 NPU 用户的训练/推理故障诊断知识库（Agent Skills 形式）**

面向华为昇腾 NPU 平台的结构化诊断知识库，按 Agent Skills 标准打包为 15 个 skill。用户把症状、框架版本与日志交给 agent，系统按症状路由（triage-tree）→ 加载候选 case 验证 → 未命中转深度排查，输出结论、证据链、修复方案与可靠度。知识分三层按需加载（路由表/case/postmortem），诊断后新知识进待审队列，按周去重升格，signal 分诊到回归测试、内容补充或显式实验，改动走 PR 人审。MIT 许可，不访问客户环境、不改生产。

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

- 三层知识按需加载：症状路由树、case 规则、postmortem 原始记录
- 15 个 skill 覆盖日常诊断、知识沉淀与维护演进四个场景
- 诊断全程写 trace，区分 case 错与执行错的误诊归因
- 支持 DSH Desktop 可视化面板，含热刷新与诊断状态条

## 适用场景

- 昇腾 NPU 上训练 hang、精度异常、性能退化时按日志定位根因
- 把散落在个人笔记与 IM 里的排障经验沉淀为可复用 case
- 多框架（mindspeed-llm、vllm-ascend、sglang 等）故障知识统一维护
- 团队按周批量沉淀与升格新诊断知识

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L12: 训练或推理在昇腾 NPU 上中断、精度异常、性能退化时，把日志与版本信息交给 agent。它按症状路由，查先验知识（官方文档与已沉淀事实）框定方向，再加载候选 case 逐条验证。未命中时继续深度排查，可按版本拉源码分析。输出定位
> L16: skill 按 Agent Skills 标准打包。可在 pi、Claude Code、Codex、MiniMax Code、DeepSeek Harness（DSH）等支持该标准的 agent 中运行；推荐 DSH，面板加载见下

## 星数曲线

```mermaid
xychart-beta
    title "pillumina/ascend-sleuth 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 22
    line [10, 11, 21]
```

2026-12-16 10 → 2026-12-21 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `218cd1fdf5c4` · [字段定义](../../DATASET.md)*
