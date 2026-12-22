# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**DeepSeek Harness 数据质量插件：为 agent 提供确定性画像/清洗/核查**

面向 DeepSeek Harness 的社区插件，注册 data_profile/data_clean/data_verify/data_report 四个确定性工具，读取工作区 CSV/TSV/JSON/JSONL（含 .gz 与可选 Office 格式），计算行列统计、缺失/重复、DAMA 六维计分卡，并按声明式规则执行清洗与核查。每次运行把报告持久化到 data_quality 存储域并返回 reportKey 供回查引用数字。所有计算为 harness 进程内纯 TypeScript，零网络、零凭据、零模型调用；安装需通过 dsh plugin 命令，可选消费 ctx.dataQuality 服务。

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

- 四个确定性工具：数据画像、声明式清洗、核查规则与指标期望、报告回读
- 可追溯报告：reportKey 回查每个数字，verifyCitations 校验引用一致性
- 零网络、零凭据、零模型调用、零原生编译的进程内纯 TypeScript 计算
- 支持 schema/行业预设契约、gzip 输入输出与可选 OfficeKit 桥

## 适用场景

- 在 agent 会话中对工作区 CSV 数据做画像与质量评分
- 按声明式规则清洗脏数据并保留逐规则审计日志
- 核查模型报告中引用的数字是否与数据集快照一致
- 渲染离线 HTML 质量报告供交付存档

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的确定性数据质量插件：四个工具（画像/清洗/核查/报告）、schema 契约与质量门禁、可追溯报告、离线 HTML、命令与可选 Web 卡片，全部围绕 harness 进程内的纯 TypeS
> L98: |外联与供应链|零网络、零凭据、零模型调用、零遥测；零原生 C++ 编译依赖|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 54 --> 57
    line [55, 56, 56]
```

2026-11-23 55 → 2026-12-22 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5d6f42aa0e9a` · [字段定义](../../DATASET.md)*
