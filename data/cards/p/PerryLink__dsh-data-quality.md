# PerryLink/dsh-data-quality

⭐ 56 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-data-quality) · [官网](https://www.npmjs.com/package/dsh-data-quality) · 个人维护 · 中文 README

**DeepSeek Harness 数据质量插件：CSV 梳理、清洗与可回查核查**

面向 DeepSeek Harness 的社区插件，将 CSV/TSV/JSON/JSONL 数据集读入后在 harness 进程内用纯 TypeScript 做确定性计算：提供 data_profile（行列数、缺失率、重复行、类型推断、DAMA 六维计分卡）、data_clean（声明式清洗规则）、data_verify（七类核查规则）与 data_report 四个工具，报告持久化到 data_quality 存储域并以 reportKey 回查，另有 verifyCitations 服务供其他插件核对引用数字。无网络、无凭据、无模型调用；依赖宿主 profile 组合存储栈，已发布 0.1.7-rc.2 线不支持会话事件。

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

- 三台确定性引擎：profile / clean / verify，纯 TypeScript 进程内计算，无网络无模型调用
- 报告以确定性 reportKey 持久化到 data_quality 存储域，模型可见数字均可回查
- verifyCitations 契约核对文档引用数字与数据集快照，状态含 verified/mismatch/not-found/unverifiable
- data_report 支持 format:html 渲染自包含离线 HTML 报告

## 适用场景

- 让 agent 在分析 CSV 时拿到可复算的画像与计分卡而非自己估算
- 按声明式规则清洗脏数据并保留逐规则审计日志
- 核查文档中引用的数据数字是否与数据集一致

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的确定性数据质量插件：行列数、缺失率、重复行、类型推断、六维计分卡与七类核查规则全部在 harness 进程内用纯 TypeScript 计算，报告落进、`data_quality` 存储域。
> L40: 给模型一份 CSV，`dsh-data-quality` 先把它读成结构化数据集，再用纯函数算出你应该知道的一切：多少行多少列、哪些列是混合类型、缺了多少、重复了多少、数值分布和离群点长什么样，最后给出一张 DAMA 六维计分卡。
> L249: 插件硬注入 `tools` 与 `storageDomain`：官方随附 profile（web/headless/sdk/acp）通过 `dsh-base` 已组合存储栈（`dsh-storage` + `dsh-storag

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-data-quality 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-11-22", "2026-11-25", "2026-12-07"]
    y-axis "stars" 52 --> 57
    line [54, 53, 54, 55, 56, 56]
```

2026-11-07 54 → 2026-12-07 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a9085420c5f9` · [字段定义](../../DATASET.md)*
