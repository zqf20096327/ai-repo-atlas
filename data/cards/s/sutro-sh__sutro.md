# sutro-sh/sutro

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/sutro-sh/sutro) · [官网](https://sutro.sh) · 组织维护

**构建并批量运行 LLM 判官、分类器与抽取器的 SDK**

Sutro 提供 Python SDK 与 CLI，面向需要离线处理表格、trace、文档等非结构化数据的团队：可定义任务型 judge/classifier/extractor（Functions），或通过 Sutro Batch 对大数据集做异步服务端推理，输入支持 Python 列表、Pandas/Polars DataFrame 与本地或 S3/HTTP 文件，输出为 Parquet/DataFrame。请求经自建 deployment URL 与 API key 认证，SDK 附带可关闭的客户端上下文头；Functions 目前处于 research preview，需联系团队获取访问权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务型 Functions：judge、classifier、extractor，可在线或批量调用
- Sutro Batch 服务端异步推理，按 GPU 小时计价，支持中断恢复与幂等重提交
- 数据源覆盖 DataFrame、本地/HTTP/S3 的 CSV、Parquet、JSONL
- 支持 dry_run 估算、双优先级队列与大结果断点续传下载

## 适用场景

- 对模型输出与 agent trace 做大规模离线评测与 QA 门禁
- 对工单、线索、文档等业务记录批量分类与结构化抽取
- 批量生成合成数据、语义标签与 embeddings
- 短视频审查类批处理任务（H.264 MP4 输入）

## 场景标签

`模型评测` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: Sutro helps teams build grounded LLM judges, classifiers, and extractors, then run them confidently at scale.
> L36: Sutro Batch is serverless async inference for high-volume AI workloads. Run Sutro Functions or pre-trained open-sou
> L177: ## Run Standalone Batch Inference

## 星数曲线

```mermaid
xychart-beta
    title "sutro-sh/sutro 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `00ffdbd248e5` · [字段定义](../../DATASET.md)*
