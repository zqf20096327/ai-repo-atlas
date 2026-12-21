# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**为 DeepSeek Harness 代理提供确定性数据画像/清洗/核查的插件**

面向 DeepSeek Harness 的社区插件，向 agent 暴露四个工具：data_profile（行列数、缺失/重复、分布、DAMA 六维计分卡）、data_clean（声明式清洗规则与审计日志）、data_verify（行规则与指标期望）、data_report（回读持久化报告并渲染离线 HTML）。每次运行写入 data_quality 存储域并返回 reportKey，模型引用的数字可通过 verifyCitations 回查快照。全部计算为 harness 进程内纯 TypeScript：无网络、无凭据、无模型调用；单次加载上限 200000 行 / 64MB，Office 格式需可选 OfficeKit 桥。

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

- 四个确定性工具：画像/清洗/核查/报告，全部纯 TypeScript、无网络无模型调用
- reportKey 可追溯：报告持久化到 data_quality 存储域，引用数字可回查（verified/mismatch/not-found/unverifiable）
- 声明式 schema 契约与行业预设，未声明 schema 时 accuracy 报 undetermined 不编造
- 支持 CSV/TSV/JSON/JSONL 及 .gz，Office 工作簿经可选 officeKit 转换

## 适用场景

- 让 agent 在不心算的情况下完成工作区 CSV 的画像与质量评分
- 按声明式规则清洗数据并保留逐规则审计日志与前后对比
- 核查 agent 生成文档中引用的数字是否与数据集快照一致
- 生成自包含离线 HTML 质量报告供交付存档

## 场景标签

`数据分析` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的确定性数据质量插件：四个工具（画像/清洗/核查/报告）、schema 契约与质量门禁、可追溯报告、离线 HTML、命令与可选 Web 卡片，全部围绕 harness 进程内的纯 TypeS
> L42: 给模型一份工作区数据（CSV/TSV/JSON/JSONL 及其 `.gz` 变体，或经可选 OfficeKit 的 Office 工作簿），`dsh-data-quality` 先把它读成结构化数据集，再用纯函数算出你应该知道的

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-21"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-22 55 → 2026-12-21 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9653e3caee49` · [字段定义](../../DATASET.md)*
