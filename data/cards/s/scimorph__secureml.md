# scimorph/secureml

⭐ 36 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/scimorph/secureml) · [官网](https://secureml.readthedocs.io) · 个人维护

**面向开发者的隐私保护 AI 开发工具库：匿名化、合规检查与隐私训练**

一个开源 Python 库，与 TensorFlow、PyTorch 集成，为处理敏感数据的 AI 开发提供工具集：K-anonymity、假名化、数据掩码等匿名化工具；通过 Opacus 与 TF Privacy 提供差分隐私训练，通过 Flower 支持联邦学习；内置 GDPR/CCPA/HIPAA/LGPD 合规预设与数据集/模型配置的风险检查器；支持基于 SDV 的合成数据生成，并提供审计日志与 HTML/PDF 合规报告。通过 pip 安装，部分功能依赖可选组件。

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

- K-anonymity、假名化、可配置数据掩码等匿名化工具
- 差分隐私训练集成 Opacus 与 TF Privacy，联邦学习集成 Flower
- GDPR/CCPA/HIPAA/LGPD 合规预设与合规检查器
- 审计日志与 HTML/PDF 合规报告、可视化仪表盘

## 适用场景

- 在训练前对含个人信息的数据集做匿名化处理
- 按 GDPR 等法规预设检查数据集与模型配置的合规性
- 用差分隐私或联邦学习在不集中数据的前提下训练模型
- 生成保留统计属性的合成表格数据用于开发测试

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L11: SecureML is an open-source Python library that integrates with popular machine learning frameworks like TensorFlow 
> L22:  - Differential privacy integration with PyTorch (via Opacus) and TensorFlow (via TF Privacy)
> L23:  - Federated learning with Flower, allowing training on distributed data without centralization

## 星数曲线

```mermaid
xychart-beta
    title "scimorph/secureml 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-04 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ab78747e0c1d` · [字段定义](../../DATASET.md)*
