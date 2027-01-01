# jiansnow/OpenLawyer

⭐ 5 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/jiansnow/OpenLawyer) · 个人维护 · 中文 README

**面向中国执业律师与当事人的本地案卷脱敏与证据台账引擎**

以「本地 MCP Server + Agent Skill + Python CLI」三种形态交付的法律案卷处理引擎，覆盖刑事、民商事、行政与非诉案件。核心机制是 L0–L2 三层全量数据化蒸馏：首次阅卷时一次性完成本地 PII 脱敏、离线 OCR、证据分类索引与全量原文切片入库，此后推理与文书撰写直接调用本地总分账以降低 Token 消耗。强制输出《案件提纲》（黄色底纹标冲突）与硬编码双样式 Excel 证据总台账，面向人类交付一律导出为 .docx/.xlsx。声明不构成律师事务所、不提供法律意见，提交前须人工终审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- L0–L2 三层总分账：全局总账、分类证据索引、脱敏原文切片
- 零信任隐私单向门：卷宗本地脱敏，工具返回值只含代号，真名本地交付阶段还原
- 跨平台离线 OCR：macOS 用 Apple Vision，Windows/Linux 用 RapidOCR（模型随 wheel 内置）
- 四级法源瀑布流校验 + 版本化交付件（SHA-256 防覆盖）

## 适用场景

- 律师首次接手大量刑事/行政案卷时做阅卷数据化与台账校对
- 当事人整理合同、流水、微信截图等杂乱材料并查漏补证
- 处理敏感案件时用零原图上云模式在本地完成 OCR 与脱敏

## 场景标签

`OCR` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11: > **全案种（刑事 · 民商事 · 行政 · 非诉）本地脱敏与 L0–L2 全量数据化蒸馏法律 AI 办案引擎**
> L12: > **「零信任本地 MCP Server + Agent Skill + Python CLI」三栖一体**：既支持不懂命令行的执业律师在 Cherry Studio / Claude Desktop / Cursor / He

## 星数曲线

```mermaid
xychart-beta
    title "jiansnow/OpenLawyer 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ea240a868d33` · [字段定义](../../DATASET.md)*
