# EnriqueNeyra/syntropy-health

⭐ 19 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/EnriqueNeyra/syntropy-health) · [官网](https://health.syntropylabs.io/) · 个人维护

**自托管个人健康记录库，聚合医疗与穿戴数据并可用自选 AI 提问**

免费开源、自托管的个人健康记录服务：通过 SMART on FHIR 连接 Epic/MyChart、Oracle Health、athenahealth 等患者门户，并接入 Apple Health、Oura、WHOOP、Fitbit 数据，去重合并后存储在本机加密 SQLite 数据库（SQLCipher）中。提供趋势图、睡眠/训练统计与一页就诊摘要打印、FHIR/CSV 导出。Ask 功能以只读查询方式用自选模型回答关于记录的问题，可选本地 Ollama/LM Studio/vLLM、自有 API key 或 MCP 应用，每次查询均记录日志。支持 Mac/Windows 安装包、Linux 脚本、Docker 与源码运行，含 iPhone 配套应用（闭源）。处于 beta，不提供诊断或医疗建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聚合患者门户（SMART on FHIR）、Apple Health、Oura、WHOOP、Fitbit 数据并去重合并
- Ask 功能可选本地模型（Ollama/LM Studio/vLLM）、API key 或 MCP 应用，AI 只读且查询有日志
- 数据存储于本机 SQLCipher 加密 SQLite，无 Syntropy 云与账户
- 内置 PDF/照片化验报告的本地 OCR 读取与 FHIR R4/CSV 导出

## 适用场景

- 把分散在各医院患者门户的化验与就诊记录集中到自己的电脑上管理
- 在本地网络内用自选模型向自己的健康记录提问
- 为家庭成员分别保存记录并在家庭内共享访问
- 把可穿戴设备的睡眠与训练数据同医疗记录放在一处查看

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L33: - **Ask with the AI you choose, or none.** Run a model on your own computer so nothing leaves your network, use you
> L145: AI reads their records. Everything else works with no AI at all.

## 星数曲线

```mermaid
xychart-beta
    title "EnriqueNeyra/syntropy-health 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 12 --> 20
    line [13, 14, 15, 16, 17, 18, 19, 19]
```

2026-12-14 13 → 2026-12-27 19（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8466e4ec4e69` · [字段定义](../../DATASET.md)*
