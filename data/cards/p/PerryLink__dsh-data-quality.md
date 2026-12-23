# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**面向 DeepSeek Harness 用户的数据质量插件：画像、清洗、核查与报告**

为 DeepSeek Harness 提供确定性数据质量能力的社区插件：4 个专用工具（data_profile/data_clean/data_verify/data_report）、/data-quality 斜杠命令、data-quality-workflow 技能与 ctx.dataQuality 服务接口。所有统计、去重、schema 契约核查与六维 DAMA 计分在宿主进程内以纯 TypeScript 完成，异常问题附带原始行证据，支持导出离线 HTML 报告。原生读取 CSV/TSV/JSON/JSONL 及 .gz，文件规模受 maxRows 与 maxFileSizeMB 上限约束；accuracy 维度在无 schema 契约时保持未判定。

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

- 六维 DAMA 计分卡（完整性/唯一性/有效性/一致性/时效性/准确性）纯 TypeScript 确定性计算
- 多格式数据接入：CSV、TSV、JSON、JSONL 及 .gz，可经 ctx.officeKit 读取 Office 工作簿
- verifyCitations/compareReports 服务：核验文本引用数字、追踪清洗前后质量变化
- 带证据行样本的离线 HTML 报告与 Web UI 结构化工具卡片

## 适用场景

- 对工作区 CSV/JSON 数据生成画像与 DAMA 质量评分
- 按 schema 契约核查数据合规性并执行规则化清洗
- 在研报输出前核验正文统计数字与底层数据一致
- 对比清洗前后的数据质量指标变化

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L23: `dsh-data-quality` 是面向 DeepSeek Harness 的确定性数据质量插件。所有统计、去重、schema 契约核查与六维 DAMA 计分均在宿主进程内以纯 TypeScript 完成，避免模型心算表格数据
> L82: DSH `>=0.3.0-rc.4 <0.4.0-0` · Node `>=24.22.3 || >=26.13.1` · 协议 `harness-profile` · 许可证 `Apache-2.0`

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-24 55 → 2026-12-23 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e54e0685a720` · [字段定义](../../DATASET.md)*
