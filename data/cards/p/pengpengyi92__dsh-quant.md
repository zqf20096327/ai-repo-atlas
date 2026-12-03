# pengpengyi92/dsh-quant

⭐ 78 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/pengpengyi92/dsh-quant) · 个人维护 · 中文 README

**面向 AI agent 的量化研究插件工具集（59 个 quant 工具）**

以 dsh-plugin 形式发布的量化研究工具集，运行在 dsh harness 的 Node 运行时中，向 agent 注册 59 个 quant_* 工具，覆盖数据、因子、回测、ML、风险、执行模拟与报告六个领域，形成 PDAT→PET 研究链路。设计上以模型为第一消费者：工具 schema 注入系统提示、等长 null 对齐、纯函数无共享状态可并行调用、零运行时依赖；数值方法带手工计算的基线测试。内部策略与私有研究不开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个 quant_* 工具覆盖数据/因子/ML/风险/执行/生态六域，quant_research_pipeline 一次调用跑完整链路
- 以 agent 为第一消费者：schema 注入系统提示、等长 null 对齐、全工具 concurrency-safe 可并行
- 0 个 Python 文件、21 个 TypeScript 源文件、零运行时依赖，数值方法带手工计算基线
- 附 UI workbench（dsh-quant-ui）与零依赖终端 CLI

## 适用场景

- 让 agent 在对话中完成数据获取、因子评估、回测到风险报告的量化研究流程
- 为自有 alpha、数据源或回测模块编写插件接入五模块框架
- 用 CLI 浏览 FICC 机构研究档案与实时行情

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L17: > **AI-native & DSH-native quant toolkit for every quant aspect** — 59 tools · 6 domains
> L47: dsh-quant's primary consumer is the **agent (the model), not the human** — a
> L66: - dsh-quant is a **dsh plugin** running inside the harness's Node runtime: same

## 星数曲线

```mermaid
xychart-beta
    title "pengpengyi92/dsh-quant 星数(近 13 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03"]
    y-axis "stars" 52 --> 80
    line [58, 59, 54, 68, 69, 72, 73, 74, 75, 76, 77, 78, 78]
```

2026-10-31 58 → 2026-12-03 78（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3530a9c0a458` · [字段定义](../../DATASET.md)*
