# pyman666/sheetlens

⭐ 7 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/pyman666/sheetlens) · 个人维护 · 中文 README

**将业务 Excel 模板确定性提取为 ERP 可用 JSON 行的 Python 工具**

面向接收供应商/客户/运营团队 .xlsx 报表并写入 ERP、库存系统或数据库的后端：基于 openpyxl 与 pandas 解析横幅行、合并表头、隐藏噪声行、宽表矩阵等脏模板，通过 JSON spec 声明式配置后提取清洗过的行，并提供 spec 预检（coverage/issue 报告）与可回放的布局漂移修补（ConfigOverride）。默认路径为纯 Python 提取，0 LLM 调用；可选的 sheetlens.llm 模块通过 ChatClient 协议接入自备 SDK，模型仅能提出配置修改提案，数据行始终由 Python 确定性提取并复验。需 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认纯 Python 确定性提取，0 LLM 调用、0 token
- 支持长表（台账）与宽表（需求/排程矩阵）两类布局及多级表头、隐藏行清理
- preview_spec 预检报告含错误/警告分级与字段覆盖率
- 可选 LLM 层仅提案配置修改（generate_spec / extract_with_repair），Python 复验后生效

## 适用场景

- 把供应商每周发来的出库台账自动转成入库 JSON
- 处理带多级表头与动态日期列的周/日需求矩阵宽表
- 模板插入行或改列名后用 ConfigOverride 修补而不改代码

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: **Turn messy business Excel templates into clean, ERP-ready JSON rows — pure Python by default (0 tokens, 0 hallucin
> L13: - **Not an AI wrapper framework.** The core package ships with zero LLM SDKs, no web framework, no database, and no
> L160: ## Optional LLM layer (`sheetlens.llm`)


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a8dbf8a5c525` · [字段定义](../../DATASET.md)*
