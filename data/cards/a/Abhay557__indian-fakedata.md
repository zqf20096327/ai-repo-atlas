# Abhay557/indian-fakedata

⭐ 25 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Abhay557/indian-fakedata) · [官网](https://abhay557.github.io/indian-fakedata/) · 个人维护

**面向测试与研究者生成符合印度人口统计的合成档案数据**

提供 Node.js/TypeScript 与 Python 两套实现的合成印度档案生成库，字段间相互关联（宗教、姓名、语言、邦、PIN 码一致），分布依据 2011 年人口普查与 NFHS-5 等公开调查数据校准。支持种子可复现、家庭关联生成、人口学约束过滤、信用/健康等社会经济结果层、印地英混合叙事文档层，以及输出 LLM 可用的 agent 人设提示词。附 CLI、校验与 PII 清除功能，仅限测试、研究、教育用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双语言实现（npm 与 PyPI 包）+ 统一 CLI
- 字段联动生成，避免自相矛盾的档案组合
- 四层数据：人口学、社会经济结果、叙事文档、agent 人设提示词
- 种子可复现，含 Verhoeff 校验码的 Aadhaar 格式模拟

## 适用场景

- 为软件测试批量生成印度人口风格的 mock 数据
- 构建带人口学约束的 ML/AI 研究数据集
- 为 LLM agent 生成带背景记忆的人设提示词
- 生成贷款申请、就诊记录等叙事文本用于仿真

## 场景标签

 · 领域:数据工具/合成数据生成

## 证据(README 行号)

> L13: A library that generates realistic fake Indian profiles, built to match **Census 2011** and other public survey num
> L109: |4|**Agent Persona Prompts**|LLM-ready system prompts + full roleplay prompts (education timeline, personality tra
> L292: This library generates **synthetic** mock data intended for software testing, development, ML/AI research, educati

## 星数曲线

```mermaid
xychart-beta
    title "Abhay557/indian-fakedata 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-22", "2026-12-24"]
    y-axis "stars" 22 --> 26
    line [23, 24, 25, 25]
```

2026-11-25 23 → 2026-12-24 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `360f5f3cf288` · [字段定义](../../DATASET.md)*
