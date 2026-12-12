# chrisgagne/grounded-forge

⭐ 10 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/chrisgagne/grounded-forge) · 个人维护

**在 Claude Code 中构建可分发、有源可溯的助手工具库**

提供一套预加载检索架构与工具构建器：源文档经 9 遍摄取协议一次性投影到参考×任务矩阵，生成 markdown 蒸馏文件；运行时通过 JSON 索引路由到对应蒸馏并回引原文页码，语义检索由 Chroma 集合作兜底。附带 6 个示例助手应用（决策、利益相关者参与、软件商业、AAR、复盘等）与只读技能。演示仅需 Node/Python，超出演示需 Claude Code 与 ANTHROPIC_API_KEY，每个源摄取约消耗 1–5 美元 Opus tokens。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 遍摄取协议将源一次性投影到参考×任务矩阵，运行时为查找而非重推导
- 每条蒸馏回引源文页码并附带证据标记，由独立跨模型审计者核查
- 演示语料含 31 个参考、5 个任务轴、126 条蒸馏与 29 个 Pass G 跳过
- npm run package 打包成作用域标注的 tarball，接收方解压后 claude . 即可运行

## 适用场景

- 为狭窄任务域构建引用原文的有源助手
- 将教练、咨询、复盘等重复性业务做成可分发的助手应用
- 把自有语料一次摄取后多次复用，避免每次重读原始文档

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: **Project once, retrieve distillations.** A retrieval architecture for source-grounded assistants that do repeated w
> L63: **Going past the demo** — opening a built app, ingesting your own source, scaffolding a fresh corpus — needs more. 

## 星数曲线

```mermaid
xychart-beta
    title "chrisgagne/grounded-forge 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-12 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `45ce867ed98a` · [字段定义](../../DATASET.md)*
