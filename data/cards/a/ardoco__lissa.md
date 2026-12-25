# ardoco/lissa

⭐ 19 · Java · MIT · 推送 2026-11-24 · [GitHub](https://github.com/ardoco/lissa) · [官网](https://ardoco.de/approaches/lissa/) · 组织维护

**用 LLM+RAG 恢复软件制品间追溯链接的研究框架**

面向软件工程研究者的追溯链接恢复（TLR）框架：读取需求、代码、架构文档等软件制品，通过 LLM 结合 RAG 生成制品间的追溯链接，输出 markdown 评估报告与 CSV 格式的链接对。支持四类任务（需求↔代码、文档↔代码、架构文档↔架构模型、需求↔需求），内置请求缓存以复现结果，支持 Redis 缓存与 prompt 优化流程。Java 实现，需 JDK 21 与 Maven 构建，配套 ICSE 2025 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM+RAG 生成软件制品间追溯链接，覆盖四类 TLR 任务
- 请求缓存机制保证结果可复现（支持 Redis）
- 提示词优化管线与 CLI 评估执行模式
- 配套 ICSE 2025 论文与机器可读引用文件

## 适用场景

- 在需求与代码之间批量生成追溯链接用于影响分析
- 评估 LLM+RAG 方法在 TLR 任务上的效果
- 为架构文档与架构模型建立关联

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L6: This framework leverages Large Language Models (LLMs) enhanced through Retrieval-Augmented Generation (RAG) to estab
> L15: LiSSA aims to provide a generic solution for Traceability Link Recovery (TLR) by utilizing LLMs in combination with
> L90: 4. Run `java -jar target/lissa-*-jar-with-dependencies.jar eval -c config.json` to run the evaluation. You can prov

## 星数曲线

```mermaid
xychart-beta
    title "ardoco/lissa 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e8ea132ac73e` · [字段定义](../../DATASET.md)*
