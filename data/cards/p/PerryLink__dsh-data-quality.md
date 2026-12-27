# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**DeepSeek Harness 的确定性数据质量插件**

面向 DeepSeek Harness 的社区插件，在宿主进程内以纯 TypeScript 完成数据画像、清洗、schema 契约核查与六维 DAMA 计分，避免模型心算表格数据。提供 data_profile/data_clean/data_verify/data_report 四个工具、/data-quality 命令、workflow 技能与 ctx.dataQuality 服务接口，支持 CSV/TSV/JSON/JSONL 及 gz 文件，输出带证据行的离线 HTML/Markdown 报告。准确性维度在无 schema 契约时保持未判定；文件读取受 workspaceRoot、扩展名白名单与行数/体积上限约束。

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

- 纯 TypeScript 确定性计算六维 DAMA 计分卡
- 4 个专用工具 + 斜杠命令 + workflow 技能
- verifyCitations 引用核查与 compareReports 清洗前后比对
- 带原始行证据的可回查离线 HTML 报告

## 适用场景

- 让 Agent 插件对 CSV 数据生成可回查的质量画像与计分卡
- 按 schema 契约核查数据并执行确定性清洗
- 核验报告中引用的统计数字是否与底层数据一致

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L23: `dsh-data-quality` 是面向 DeepSeek Harness 的确定性数据质量插件。所有统计、去重、schema 契约核查与六维 DAMA 计分均在宿主进程内以纯 TypeScript 完成，避免模型心算表格数据
> L13: > 社区插件，与 DeepSeek 官方无关。唯一上游仓库：PerryLink/dsh-data-quality（Gitee 镜像）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-28 56 → 2026-12-27 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f0087fddf2d9` · [字段定义](../../DATASET.md)*
