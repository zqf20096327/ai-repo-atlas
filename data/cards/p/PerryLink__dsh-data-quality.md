# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**DeepSeek Harness 数据质量插件：画像、清洗、核查与 DAMA 计分**

面向 DeepSeek Harness 的社区插件，在工作区数据上执行确定性数据质量分析：所有统计、去重、schema 契约核查与六维 DAMA 计分均在宿主进程内以纯 TypeScript 完成，避免模型心算表格。提供 data_profile/data_clean/data_verify/data_report 四个工具、/data-quality 命令、工作流技能与 ctx.dataQuality 服务接口，报告可导出为带证据行的离线 HTML。运行需 DSH 0.4.0-alpha 版本段与 Node 特定版本，文件读取受 workspaceRoot、扩展名白名单与行数/体积上限约束；无 schema 契约时 accuracy 维度保持未判定。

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

- 确定性六维 DAMA 计分卡，纯 TypeScript 在宿主进程内计算
- 支持 CSV/TSV/JSON/JSONL 及 .gz 读取，可经 ctx.officeKit 读工作簿
- verifyCitations 引用核查与 compareReports 清洗前后比对
- 所有异常附带受 evidenceRowLimit 约束的原始行证据

## 适用场景

- 对工作区的 CSV/JSON 数据生成画像与质量计分卡
- 按 schema 契约与质量门禁核查数据合规性
- 按显式规则清洗数据并保留原始文件以对比指标变化
- 插件输出报告前自动核验正文统计数字与底层数据一致

## 场景标签

 · 领域:开发工具/数据质量

## 证据(README 行号)

> L23: `dsh-data-quality` 是面向 DeepSeek Harness 的确定性数据质量插件。所有统计、去重、schema 契约核查与六维 DAMA 计分均在宿主进程内以纯 TypeScript 完成，避免模型心算表格数据
> L82: DSH `>=0.4.0-alpha.1 <0.5.0-0` · Node `>=24.22.3 || >=26.13.1` · 协议 `harness-profile` · 许可证 `Apache-2.0`

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-11-27 56 → 2026-12-26 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `59dfa0e8ad49` · [字段定义](../../DATASET.md)*
