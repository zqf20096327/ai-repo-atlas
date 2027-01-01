# PerryLink/dsh-data-quality

⭐ 57 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**为 DSH agent 提供确定性数据画像/清洗/核查的插件**

面向 DeepSeek Harness 的社区插件，将数据画像、清洗、schema 契约核查与报告生成从模型心算改为宿主进程内纯 TypeScript 的确定性计算。提供 data_profile/data_clean/data_verify/data_report 4 个工具、/data-quality 命令、workflow 技能与 ctx.dataQuality 跨插件服务，支持 CSV/TSV/JSON/JSONL 及 gz，输出六维 DAMA 计分卡与带证据行的离线 HTML 报告；通过 workspaceRoot、扩展名白名单、行数与文件体积上限约束安全边界。要求 DSH 0.4.x 与特定 Node 版本。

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

- 纯 TypeScript 确定性计算六维 DAMA 计分卡，accuracy 无契约时标注未判定
- 4 个工具 + 斜杠命令 + workflow 技能 + ctx.dataQuality 服务接口
- 报告附原始行证据，支持 compareReports 追踪清洗前后变化
- workspaceRoot/扩展名白名单/行数与体积上限的安全边界

## 适用场景

- 让 DSH agent 直接对工作区 CSV/JSON 数据生成质量画像与计分卡
- 按 schema 契约做数据合规门禁核查
- 核验报告正文数字与底层数据是否一致
- 清洗前保留原文件并比对前后质量指标

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L13: > 社区插件，与 DeepSeek 官方无关。唯一上游仓库：PerryLink/dsh-data-quality（Gitee 镜像）。
> L27: `dsh-data-quality` 是面向 DeepSeek Harness 的确定性数据质量插件。所有统计、去重、schema 契约核查与六维 DAMA 计分均在宿主进程内以纯 TypeScript 完成，避免模型心算表格数据
> L90: DSH `>=0.4.0-rc.1 <0.5.0-0`（已对齐 `0.4.1-alpha.1` PTC 默认模式：只读 `data_profile` / `data_verify` / `data_report` 标注 `isCo

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-28", "2027-01-01"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-12-02 56 → 2027-01-01 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a225bcaf3f33` · [字段定义](../../DATASET.md)*
