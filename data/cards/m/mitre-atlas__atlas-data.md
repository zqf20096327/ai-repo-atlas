# mitre-atlas/atlas-data

⭐ 224 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/mitre-atlas/atlas-data) · [官网](https://atlas.mitre.org) · 组织维护

**AI 系统对抗 TTP 知识库 MITRE ATLAS 的数据分发与工具库**

分发 MITRE ATLAS（针对 AI 系统的对抗战术与技术知识库）的权威 YAML 数据，并附带解析、校验、转换与编写的 Python 工具。数据模型包含 Matrix、Tactic、Technique、Mitigation、Case Study、Entity、Software 等对象及类型化关系；按内容版本与格式版本双轨发布，每月更新。YAML 可直接消费，Python 包需 uv 与 Python 3.12+；可生成 STIX、Excel、ATT&CK Navigator 层与 Attack Flow 等派生格式，并通过 REST API 支持编辑工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 文件为 ATLAS 数据权威来源，可直接消费
- 提供解析、schema 校验与成熟度发布检查工具
- 支持生成 STIX、Excel、Navigator layers、Attack Flows
- REST API 编写工作流：导入-编辑-导出-审查

## 适用场景

- 查询针对 AI 系统的对抗战术与技术条目
- 将 ATLAS 数据转换为 STIX 或 Excel 格式用于安全分析
- 通过 REST API 编辑并提交 ATLAS 内容更新

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository distributes data for MITRE ATLAS&trade; (Adversarial Threat Landscape for AI Systems), a public know
> L5: It includes supporting tools for parsing, validating, converting, and authoring ATLAS data.
> L14: The YAML files can be consumed directly; Python setup is only needed for the

## 星数曲线

```mermaid
xychart-beta
    title "mitre-atlas/atlas-data 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 208 --> 225
    line [209, 210, 211, 212, 213, 214, 217, 218, 220, 221, 222, 223, 224, 224]
```

2026-11-27 209 → 2026-12-26 224（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8cc047783c49` · [字段定义](../../DATASET.md)*
