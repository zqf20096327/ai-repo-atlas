# openmed-labs/openmed-agent

⭐ 37 · Apache-2.0 · 推送 2026-11-07 · [GitHub](https://github.com/openmed-labs/openmed-agent) · [官网](http://agent.openmed.life/) · 组织维护

**面向临床工作流的终端 AI 代理：预授权、编码审计与文档**

OpenMed Agent 是一个在终端运行的 CLI AI 代理，供临床医生、医疗运营人员和技术团队处理临床记录、预授权与申诉、ICD-10 编码审计、临床文档生成（SOAP 草稿）、诊疗协调以及消费级健康数据摘要。通过 openmed config 配置 API key 与模型后进入终端工作区，输出带引用的可审阅草稿；支持无头模式单次运行并输出 JSON 收据，提供 DEID/STRICT 模式限制本地文件与原始记录内容进入模型。通过访问邀请获取安装链接；1.0 为最终发布线，不再计划新版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端工作区内提供可审阅的工作流草稿、引用与差异对比
- 无头模式 openmed agent --once 输出干净答案、可选 JSON 收据与退出码
- DEID/STRICT 模式强制拒绝读取本地文件与返回原始记录内容的工具
- 覆盖 ICD-10/CPT/SNOMED CT/LOINC/RxNorm 等医学术语与编码工具集

## 适用场景

- 审阅预授权请求、覆盖标准与拒赔证据并生成草稿
- 审计 ICD-10 编码与 HCC/RAF 上下文
- 把诊疗笔记或转录转为结构化临床文档与 SOAP 草稿
- 摘要 Apple Health/FHIR 导出与化验文件，整理时间线与随访任务

## 场景标签

 · 领域:医疗健康/临床工作流工具

## 证据(README 行号)

> L3: > Clinical AI in your terminal — medical workflows, coding and terminology tools, and reviewable output.
> L5: OpenMed Agent helps clinicians, healthcare operators, and technical teams work with clinical records, prior authoriz
> L13: - **Headless runs:** `openmed agent --once` runs one request through the agent and its tools, then exits with a cle

## 星数曲线

```mermaid
xychart-beta
    title "openmed-labs/openmed-agent 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-23", "2026-12-07"]
    y-axis "stars" 33 --> 38
    line [34, 36, 37, 37]
```

2026-11-07 34 → 2026-12-07 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `dbfc73ada0df` · [字段定义](../../DATASET.md)*
