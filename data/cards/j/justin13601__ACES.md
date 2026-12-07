# justin13601/ACES

⭐ 51 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/justin13601/ACES) · [官网](https://eventstreamaces.readthedocs.io/en/latest/) · 组织维护

**为医疗研究者从事件流 EHR 数据自动提取任务队列的 Python 库**

ACES（Automatic Cohort Extraction System）是一个 Python 库，用于从事件流格式的时间序列数据集（如电子健康记录 EHR）中提取任务特定的研究队列。用户以 YAML 配置文件定义谓词、触发事件与时间窗口约束，库据此查询数据集，输出满足条件的受试者数据框及各窗口起止时间戳与谓词计数。支持 MEDS 与 ESGPT 两种数据标准，也支持任意自定义事件流 schema。提供 CLI（aces-cli）与 Python API 两种使用方式，附 6 个常见任务的示例配置。面向为模型训练准备数据的研究者与开发者和做回顾性分析的临床人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配置语言定义谓词与窗口，无需复杂 dataframe 查询技能
- 原生支持 MEDS 与 ESGPT 数据标准及任意自定义事件流 schema
- 提供 aces-cli 命令行与 Python API 两种调用方式
- 支持正则、多列/多值约束、派生谓词与静态变量约束

## 适用场景

- 为医疗基础模型训练定义并提取 EHR 数据子集
- 临床回顾性研究按病种或人群提取定制队列
- 基于任务而非数据的基准构建（配合 MEDS-DEV）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L28: Automatic Cohort Extraction System (ACES) is a library that streamlines the extraction of task-specific cohorts fro
> L32: Currently, two data standards are directly supported: the Medical Event Data Standard (MEDS) standard and the Event
> L41: pip install es-aces

## 星数曲线

```mermaid
xychart-beta
    title "justin13601/ACES 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-15", "2026-12-07"]
    y-axis "stars" 49 --> 52
    line [50, 51, 51]
```

2026-11-07 50 → 2026-12-07 51（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `c1279cdab983` · [字段定义](../../DATASET.md)*
