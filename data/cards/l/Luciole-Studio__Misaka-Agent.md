# Luciole-Studio/Misaka-Agent

⭐ 257 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Luciole-Studio/Misaka-Agent) · 组织维护 · 中文 README

**面向人文社科研究的多智能体研究系统**

MISAKA 将一个研究问题组织为有向无环图：协调者 Last Order 拆解问题并制定计划，专职 Sister 分别在各自领域检索与阅读，红队对结论进行审查，最终在项目文件夹生成引用可溯源至页码与字符偏移的研究文章。研究计划、任务卡、各版本结论等以 Markdown 保存在作为 git 仓库的项目中；每次分支展开需用户在对话中批准。支持桌面 GUI 与独立 CLI，需要 uv、git、ripgrep、fd、poppler 及模型 API 密钥或订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DAG 结构的多分支研究图，节点并行展开、收敛线在交汇处整合
- Sister 以技能分层方式被调用，各自携带专属技能与模型（Claude/GPT/Gemini/本地模型）
- 引用可溯源到页码与字符偏移，过程文件以 git 仓库留存
- 桌面安装包内置 web workbench、CLI 与隔离 Python 运行时

## 适用场景

- 对一个人文社科问题做多路径研究并产出可溯源的报告
- 文献综述与跨文献的覆盖表梳理
- 让多个专职 agent 并行完成检索、阅读与红队审查

## 场景标签

`多智能体` `RAG` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Pairing a DAG with symptomatic reading to unearth plural narratives: an AI agent architecture built for the humanit
> L27: the final report arrives in your project folder as a research article, every citation traceable.
> L58: misaka setup     # sign in, choose a model, create your first two Sisters

## 星数曲线

```mermaid
xychart-beta
    title "Luciole-Studio/Misaka-Agent 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-26"]
    y-axis "stars" 256 --> 270
    line [261, 262, 265, 266, 268, 269, 262, 261, 257, 257]
```

2026-11-27 261 → 2026-12-26 257（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `f5f67ba645ed` · [字段定义](../../DATASET.md)*
