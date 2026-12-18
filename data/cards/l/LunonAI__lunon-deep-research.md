# LunonAI/lunon-deep-research

⭐ 84 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/LunonAI/lunon-deep-research) · [官网](https://lunon.ai) · 组织维护

**自研深度研究 agent：一个问题生成带引用的结构化报告**

自主研究 agent，接收一个问题后经 plan→research→write→edit 四阶段流水线输出带引用的研究报告：规划阶段产出类型化计划（48–64 条研究查询与验收标准），研究阶段派出五个隔离上下文的专家 agent 带证据去重与缺口补全写入记忆库，写作阶段按 grounding→score→regen 循环分节起草，编辑阶段含可选中文 DeepSeek 改写、可读性重写与九遍确定性清理链。支持 DRB 格式查询文件的批量运行。运行需自备 OpenAI/Anthropic/OpenRouter/Exa/Jina 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段流水线（plan→research→write→edit）经类型化 PipelineState 传递状态
- 五个并行研究专家 agent，64 工具预算与证据去重、缺口补全
- 确定性后处理链负责引用规范化、标题编号与交叉引用修复
- 每个模型角色可用单个环境变量（DR_ROLE_<ROLE>）替换

## 适用场景

- 对硬问题生成带完整引用的深度研究报告
- 批量运行 DRB 格式查询文件产出报告集
- 中文问题走可选 DeepSeek 中文写作通道

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An autonomous research agent that turns one question into a structured, fully-cited report.
> L12: Give it a hard question. It works out what you're actually asking, searches the open web, drafts the report section
> L18: A question moves through four stages — **plan → research → write → edit** — each passing typed state to the next:

## 星数曲线

```mermaid
xychart-beta
    title "LunonAI/lunon-deep-research 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-15", "2026-12-18"]
    y-axis "stars" 81 --> 85
    line [82, 83, 84, 84]
```

2026-11-29 82 → 2026-12-18 84（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `86f9bb5db086` · [字段定义](../../DATASET.md)*
