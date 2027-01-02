# pillumina/ascend-sleuth

⭐ 123 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pillumina/ascend-sleuth) · [官网](https://pillumina.github.io/ascend-sleuth/) · 组织维护 · 中文 README

**面向昇腾 NPU 开发者的训练/推理故障诊断知识库**

以 Agent Skills 标准打包的昇腾 NPU 故障诊断知识库，覆盖中断（卡住、崩溃、OOM）、精度异常（loss 发散、FP8 下降）与性能退化三类问题。知识分三层按需加载：症状路由表、按框架组织的 case 规则、原始 postmortem 记录；agent 按症状匹配案例、核对版本与日志证据后给出修复与回退建议，全程写 trace。新案例须审核、去重后入库，高风险改动走 PR 人审。16 个 skill 通过项目级链接在 pi、Claude Code、Codex、DSH 等 agent 中加载使用。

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

- 三层知识结构：症状路由 YAML、case 规则、postmortem 原始记录按需加载
- 16 个 skill 覆盖诊断、知识沉淀与库自演进三类闭环
- 案例带版本范围、命中数与误诊数字段，误诊归因靠 trace 区分
- 支持 A2-910B、A3-910C、A5-950 平台的适用条件标注

## 适用场景

- 训练在固定 step 卡住或通信超时时按症状定位根因
- 排查 mindspeed-llm、vllm-ascend 等框架的精度或性能问题
- 把团队排查笔记整理成可复用的审核案例入库
- 在 DSH Desktop 面板中跟踪诊断进度与知识库状态

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3:  昇腾 NPU 训练与推理故障诊断知识库
> L14: ascend-sleuth 帮你排查昇腾 NPU 上的训练和推理问题，包括中断（卡住、崩溃、内存不足）、精度异常（loss 发散、FP8 精度下降）和性能退化（吞吐下降、通信耗时占比过高）。它把散落在笔记、聊天记录和 wiki 里
> L18: skill 按 Agent Skills 标准打包，可在 pi、Claude Code、Codex、MiniMax Code、DeepSeek Harness（DSH）等支持该标准的 agent 中运行；推荐 DSH，面板加载见下

## 星数曲线

```mermaid
xychart-beta
    title "pillumina/ascend-sleuth 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 134
    line [10, 11, 21, 25, 30, 39, 53, 60, 71, 76, 96, 109, 123, 123]
```

2026-12-16 10 → 2027-01-02 123（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6f011a9a1b84` · [字段定义](../../DATASET.md)*
