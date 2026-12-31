# IBM/READI

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/IBM/READI) · 组织维护

**面向 AI 数据管线的隐私引擎：检测 PII/PHI 并去标识化与风险评估**

READI 是一个 pip 可安装的 Python 隐私引擎，嵌入数据与 ML 管线中执行三个环节：检测（40+ 标识符类型、6 个地区，支持可插拔 NER 抽取器）、缓解（文本策略化掩码：删除/打标/哈希/保格式；表格数据的 k-匿名、l-多样性、t-紧密性格匿名化，基于 Mondrian/OLA/FLASH）、风险评估（准标识符发现、重识别与唯一性估计、信息损失度量）。基于 IBM 数据隐私工具链的同行评审研究成果构建，另可经 FastAPI 提供 REST 服务，支持 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 标识符类型检测，覆盖 6 个地区，支持 Hugging Face/spaCy/Stanza/Presidio 可插拔 NER
- 策略驱动的文本掩码框架（删除、打标、哈希、保格式）
- 基于 Mondrian/OLA/FLASH 的格匿名化与 k-匿名/l-多样性/t-紧密性形式化隐私约束
- 准标识符发现、重识别估计与信息损失度量的风险评估

## 适用场景

- 训练 LLM 前对文本与表格数据做 PII/PHI 去标识化
- 医疗临床文本的去标识化与合规处理（GDPR/HIPAA）
- DPIA 与数据治理审查中的重识别风险量化
- 以 REST 服务形式为远程管线提供隐私检测

## 场景标签

 · 领域:数据隐私/安全

## 证据(README 行号)

> L11: > **The privacy engine for AI data pipelines** — detect, mitigate, and assess privacy risk in Python, from free tex
> L13: READI is a pip-installable engine that slots into data and ML pipelines: find personal and sensitive information, a
> L40: For tabular data, lattice-based anonymization with formal privacy constraints (k-anonymity, l-diversity, t-closenes

## 星数曲线

```mermaid
xychart-beta
    title "IBM/READI 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-23 11 → 2026-12-31 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `26c337242819` · [字段定义](../../DATASET.md)*
