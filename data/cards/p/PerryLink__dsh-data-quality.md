# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供确定性数据画像/清洗/核查的插件**

面向 DeepSeek Harness 的社区插件，提供四个工具：data_profile（行列数、混合类型、缺失/重复、分布与 DAMA 六维计分卡）、data_clean（dedupe/fill-missing/coerce-type 等声明式清洗规则，绝不覆盖源文件）、data_verify（行规则与指标期望门禁）、data_report（回读持久化报告与离线 HTML 渲染）。每次运行写入 data_quality 存储域并返回可回查的 reportKey，含 verifyCitations 引用核查契约。所有计算为 harness 进程内纯 TypeScript，无网络、无凭据、无模型调用；限制包括仅支持 CSV/TSV/JSON/JSONL 及 .gz 与经可选 OfficeKit 的 Office 工作簿，行数/文件大小有硬上限。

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

- 四个工具：画像/清洗/核查/报告，输出可凭 reportKey 回查的持久化报告
- DAMA 六维计分卡，未声明 schema 时 accuracy 报 undetermined 而非编造
- verifyCitations 契约核查文档引用数字与数据集快照是否一致
- 纯 TypeScript 进程内计算，无网络、无凭据、无模型调用

## 适用场景

- 让 agent 对工作区 CSV 做数据画像并拿到确定性计分卡
- 按声明式规则清洗数据且不覆盖源文件
- 在数据上设置 schema 契约与质量门禁
- 核查 agent 文档中引用的数字是否与数据集一致

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的确定性数据质量插件：四个工具（画像/清洗/核查/报告）、schema 契约与质量门禁、可追溯报告、离线 HTML、命令与可选 Web 卡片，全部围绕 harness 进程内的纯 TypeS
> L42: 给模型一份工作区数据（CSV/TSV/JSON/JSONL 及其 `.gz` 变体，或经可选 OfficeKit 的 Office 工作簿），`dsh-data-quality` 先把它读成结构化数据集，再用纯函数算出你应该知道的

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-25", "2026-12-19"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-11-20 54 → 2026-12-19 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `807ea3d58342` · [字段定义](../../DATASET.md)*
