# pillumina/ascend-sleuth

⭐ 96 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/pillumina/ascend-sleuth) · [官网](https://pillumina.github.io/ascend-sleuth/) · 组织维护 · 中文 README

**昇腾 NPU 训练/推理故障诊断知识库，供 agent 按症状检索定位根因**

将散落在笔记与 IM 中的昇腾 NPU 故障经验整理为结构化知识库，覆盖中断、精度异常、性能退化三类问题与 A2/A3/A5 三代平台。诊断时 agent 按症状路由，加载三层知识（症状映射、case 规则、原始定位记录）逐条验证，可按版本拉源码分析，输出结论、证据链与修复建议；新知识进入待审队列经 PR 人审沉淀。以 Agent Skills 标准打包，16 个 skill 可在 pi、Claude Code、Codex、DSH 等 agent 中运行，不直接访问客户环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层知识按需加载：症状路由、读侧视图过滤、全文验证
- 诊断/沉淀/演进三闭环：新 case 入待审队列，所有改动经 PR 人审
- 16 个 skill 按 Agent Skills 标准打包，支持多 agent 运行
- 提供 DSH Desktop 插件面板与一键安装脚本

## 适用场景

- 昇腾训练 hang/OOM 时粘贴日志让 agent 定位根因
- 把工单 issue 沉淀为可检索的诊断 case
- 推理框架 vllm-ascend 报错时查先验知识与修复方案
- 团队按版本维护 NPU 故障排查经验库

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3:  昇腾 NPU 训练与推理故障诊断知识库
> L14: ascend-sleuth 把这些经验整理成结构化知识库。遇到问题时，agent 按症状路由，查先验知识（官方文档与已沉淀事实）框定方向，再加载候选 case 逐条验证；未命中时继续深度排查，可按版本拉源码分析，最后输出定位结论与
> L18: skill 按 Agent Skills 标准打包，可在 pi、Claude Code、Codex、MiniMax Code、DeepSeek Harness（DSH）等支持该标准的 agent 中运行；推荐 DSH，面板加载见下

## 星数曲线

```mermaid
xychart-beta
    title "pillumina/ascend-sleuth 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 104
    line [10, 11, 21, 25, 30, 39, 53, 60, 71, 76, 96]
```

2026-12-16 10 → 2026-12-30 96（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `293eebfb801e` · [字段定义](../../DATASET.md)*
