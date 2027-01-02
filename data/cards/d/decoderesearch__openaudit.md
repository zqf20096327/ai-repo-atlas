# decoderesearch/openaudit

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/decoderesearch/openaudit) · [官网](https://openaudit.com) · 组织维护

**AI 模型安全的公开评测记录平台：汇总发布物并自跑评测**

OpenAudit 将实验室发布的 system card、安全报告、承诺与事件汇总入库，并通过自建的 eval runner（基于 Python Inspect）对模型运行公开安全评测，输出带来源、transcript 与日志的模型卡片。仓库包含 Next.js 站点、Python 评测执行器、YAML 数据 schema、种子数据与外部提交检查。评测日志存 S3 兼容桶（R2/MinIO），数据集错误样本由人工确认后从调整后通过率中剔除。本地运行需 Node 24、pnpm、uv 与 Postgres 16。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收集实验室发布的安全报告、承诺、事件并提供来源与日志
- 基于 Inspect 的 eval runner 自行运行公开安全评测
- 为每个模型生成含引用链接的 OpenAudit 卡片
- 外部提交的方法变体与 harness 附带校验机制

## 适用场景

- 查阅各 AI 实验室安全评测结果的公开记录
- 提交自己的安全方法变体供公开评测
- 本地部署站点与 runner 运行安全评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: OpenAudit is an open record of AI model safety. It collects what labs
> L14: |`apps/runner`|The eval runner (Python, Inspect). It takes runs from the queue, runs them, and imports the results,
> L18: |`evals`|Harnesses that run our evals of safety methods (lenses, probes, sparse autoencoders).|

## 星数曲线

```mermaid
xychart-beta
    title "decoderesearch/openaudit 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `aadb773e2661` · [字段定义](../../DATASET.md)*
