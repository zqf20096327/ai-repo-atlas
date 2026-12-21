# sutro-sh/sutro

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/sutro-sh/sutro) · [官网](https://sutro.sh) · 组织维护

**供团队批量构建并运行 LLM 评判器、分类器与抽取器**

Sutro 是一个 Python SDK/CLI，用户先定义任务并部署可复用的 Sutro Functions（评判器、分类器、抽取器），再通过 serverless 异步 Batch 推理在表格、文档等非结构化数据上大规模运行，也支持直接调用预训练开源 LLM 做批量推理。提供 DataFrame 输入输出、S3 数据集可恢复下载、作业管理、多模型对比与嵌入生成。Functions 目前处于 research preview，需联系获取访问权限；请求需配置部署 URL 与 API key，作业数据默认保留 90 天。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Sutro Functions：按偏好对齐的任务型评判器/分类器/抽取器，可在线或批量调用
- Sutro Batch：按 GPU 小时计费的 serverless 异步推理，支持生产级优先级与干跑估算
- SDK 接受 lists、Pandas/Polars DataFrame、本地与 HTTP(S) 的 CSV/Parquet/TXT 等数据源
- CLI 提供可恢复的 S3 数据集提交、作业列表/状态/结果下载

## 适用场景

- 对客服坐席对话或 agent 轨迹做 pass/fail 评判与 QA 门禁
- 批量分类工单、线索、文档等业务记录
- 从文档中抽取结构化字段并规范化 schema
- 大规模 LLM 评测与合成数据生成

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: Sutro helps teams build grounded LLM judges, classifiers, and extractors, then run them confidently at scale.
> L36: Sutro Batch is serverless async inference for high-volume AI workloads. Run Sutro Functions or pre-trained open-sou

## 星数曲线

```mermaid
xychart-beta
    title "sutro-sh/sutro 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-22 19 → 2026-12-21 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `78d7ed62e3a8` · [字段定义](../../DATASET.md)*
