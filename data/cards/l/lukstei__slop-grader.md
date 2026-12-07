# lukstei/slop-grader

⭐ 37 · TypeScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/lukstei/slop-grader) · 个人维护

**逐行并行规则评分器：检查文本中的 AI 套话与写作模式**

基于 Jev 模型的规则评分 CLI：将 Markdown/JSON 规则集与文本逐行匹配，每条规则对每行独立并行判定，不做全文生成式评审。行级规则带 ±10 行上下文填充与批次分组（最多 255 行/批），文档级规则单请求评估；按行内容哈希做增量缓存，未改动行零 API 调用。工作流分两步：CLI 输出评分结果，用户将其交给 AI agent 生成修改计划。需 Node.js 18+ 及 typesafe.ai 或 OpenRouter 的 API key。内置 no-ai-slop、文章评分、技术文档、英/德语法 5 个规则集，支持自定义规则与 --check 离线校验。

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

- 每条规则对每一行并行独立判定，无跳行漏检
- 行哈希增量缓存：未修改行零 API 调用
- 内置 5 类规则集，支持自定义 Markdown/JSON 规则与离线 --check 校验
- 终端输出供 agent 修复计划，JSON 输出供 CI 管道

## 适用场景

- 检查草稿中的 AI 写作腔、填充副词与修辞套路
- 审查技术文档缺失代码示例、步骤混乱等问题
- 扫描代码 diff 中的吞错、硬编码凭据
- 审计 CSV 交易记录或合同中超过阈值的条款

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L11: Rule-based slop grader for text files, powered by Jev.
> L18: `slop-grader` runs as a two-step loop: grade text with the CLI, then paste the output to your AI agent to plan the 
> L100: `slop-grader` uses a System One model (Jev). System One models answer discrete semantic questions with typed proba

## 星数曲线

```mermaid
xychart-beta
    title "lukstei/slop-grader 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-12-07"]
    y-axis "stars" 35 --> 39
    line [36, 38, 37, 37]
```

2026-11-07 36 → 2026-12-07 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9ae4139b81d5` · [字段定义](../../DATASET.md)*
