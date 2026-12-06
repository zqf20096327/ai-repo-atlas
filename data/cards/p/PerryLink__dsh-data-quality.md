# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**DeepSeek Harness 的确定性数据质量插件：梳理/清洗/核查 CSV**

面向 DeepSeek Harness 的社区插件，为 agent 提供四个数据工具：data_profile（行列数、缺失率、重复行、类型推断、DAMA 六维计分卡）、data_clean（声明式清洗规则：去重、填充缺失、类型转换、单位归一等）、data_verify（七类核查规则）与 data_report（回读持久化报告）。所有计算在 harness 进程内用纯 TypeScript 完成，无网络、无凭据、无模型调用；报告写入 data_quality 存储域并以确定性 reportKey 供回查。通过 dsh plugin 命令安装，依赖宿主 profile 组合存储栈。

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

- 四工具表面：data_profile / data_clean / data_verify / data_report
- 确定性计算：同一输入同一输出，模型不参与算术
- 报告持久化到 data_quality 存储域，凭 reportKey 回查
- verifyCitations 契约核查文档引用数字与数据集快照是否一致

## 适用场景

- 让 agent 梳理工作区里的 CSV 数据而不靠模型心算
- 按声明式规则清洗数据并保留逐规则审计日志
- 核查文档中引用的数据数字是否与数据集一致
- 生成可离线查看的 HTML 数据质量报告

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的确定性数据质量插件：行列数、缺失率、重复行、类型推断、六维计分卡与七类核查规则全部在 harness 进程内用纯 TypeScript 计算，报告落进、`data_quality` 存储域。
> L91: - **`ctx.dataQuality` 服务** —— 其他插件可选消费的 Cordis 服务（`inject = ['dataQuality']`）。除支撑工具的三个数据集操作外，还实现冻结的 `verifyCitation

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-11-22", "2026-11-25", "2026-12-06"]
    y-axis "stars" 52 --> 57
    line [54, 53, 54, 55, 56, 56]
```

2026-11-06 54 → 2026-12-06 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `877859f4b954` · [字段定义](../../DATASET.md)*
