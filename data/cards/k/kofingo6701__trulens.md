# kofingo6701/trulens

⭐ 506 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/kofingo6701/trulens) · [官网](https://kofingo6701.github.io/trulens/) · 组织维护

**Python LLM 应用的可观测与评估库：追踪调用并用反馈函数评分**

面向 Python LLM 应用的可观测性与评估库：通过 TruSession/TruChain/TruRecorder 包装应用入口记录 LLM 调用轨迹，用 trulens_eval 反馈函数库对相关性、groundedness 等维度打分，并在本地仪表盘中逐条查看记录、对比不同运行、导出记录或序列化数据供团队评审。README 以 Windows 10/11 为主要说明环境，采用 MIT 许可，文档以参考页形式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TruSession/TruChain/TruRecorder 包装应用以记录 LLM 轨迹
- 反馈函数对相关性、评分、groundedness 等维度打分
- 本地仪表盘查看记录级评分、对比运行并导出结果
- 支持将 TruSession 数据序列化为文件或导出 CSV

## 适用场景

- 调试 RAG 链时追踪 LLM 调用并按相关性评分定位低分记录
- 修改系统提示词后重跑评估并对比前后运行结果
- 团队评审时导出低分 groundedness 记录清单附在评审笔记中

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L19: An ML engineer at a small applied research group, three years into building retrieval and chat assistants in Python
> L31: I begin with a tiny script that wraps only the chain I am debugging, with `TruRecorder` around the app and two or t

## 星数曲线

```mermaid
xychart-beta
    title "kofingo6701/trulens 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 552
    line [37, 185, 261, 371, 436, 506]
```

2026-12-24 37 → 2026-12-30 506（+469）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `19f4aff37218` · [字段定义](../../DATASET.md)*
