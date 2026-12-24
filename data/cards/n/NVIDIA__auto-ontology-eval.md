# NVIDIA/auto-ontology-eval

⭐ 267 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/NVIDIA/auto-ontology-eval) · 组织维护

**衡量 Auto-Ontology 本体对 text-to-SQL 准确率提升的评测工具包**

NVIDIA 发布的 text-to-SQL 评测工具包，围绕 Auto-Ontology 本体做对照实验：对同一模型分别以仅 schema 提示与本体检索两种方式提问，用确定性 SQL 执行验证器对两臂打分，输出准确率差异及被修复/被破坏的问题清单。支持 BIRD、BEAVER、FDABench-Lite、BIRD-Interact 等基准，也允许接入自有数据库（填写评测 JSON 并注册数据集）。依赖 uv、Python 3.13、带 pgvector 的 Postgres（可由 Auto-Ontology 的 Docker Compose 提供）与模型 API key。评分不含 LLM judge。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一模型双臂对照（schema-only vs ontology 检索），确定性执行验证器打分
- 输出准确率差值及被本体修复/破坏的问题清单
- 覆盖 BIRD、BEAVER、FDABench-Lite、BIRD-Interact 等公开基准与自有数据集
- 高失败率运行自动扣留头条数字以避免误读

## 适用场景

- 量化 Auto-Ontology 本体在我的数据库上对 text-to-SQL 准确率的贡献
- 在 BIRD 等公开基准上复现对照评测
- 定位本体导致模型出错的具体问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: A trustworthy accuracy number needs a control. The eval asks one question: how
> L17: scores the SQL from both arms with one deterministic verifier. The result is a
> L47: is deterministic, with no LLM judge.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology-eval 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 185 --> 274
    line [192, 197, 199, 201, 203, 212, 216, 222, 223, 225, 226, 229, 234, 236, 237, 239, 243, 246, 251, 255, 258, 260, 264, 266, 267]
```

2026-11-25 192 → 2026-12-24 267（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `fb32fd75c2eb` · [字段定义](../../DATASET.md)*
