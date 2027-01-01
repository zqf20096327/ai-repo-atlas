# vishalvivek14332-source/Brief-Ready

⭐ 3 · Python · 推送 2026-12-13 · [GitHub](https://github.com/vishalvivek14332-source/Brief-Ready) · [官网](https://briefready-sltr.onrender.com) · 个人维护

**把模糊客户需求转为结构化项目简报的需求分析平台**

基于 React 与 Flask 的客户需求分析平台，调用 Google Gemini 将非正式客户消息与上传的需求文档转为结构化项目简报、交付物清单与分级澄清问题。后端以确定性校验（Pydantic v2）核对每条结论的原文引证，标记模糊措辞、检测需求冲突并记录解决状态，未确认项显式标注待定。支持 PDF/DOCX/TXT/MD 上传、逐用户历史记录、访客演示模式与 PDF/DOCX 导出；登录先行，AI 输出需人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抽取原子需求并附逐字原文引证，后端确定性核验引证真实性
- 冲突检测与分级（Unresolved/Resolved/Needs Client Clarification）
- 模糊措辞检测（如 fast/modern/simple）与 High/Medium/Low 澄清问题排序
- 上传 .pdf/.docx（5MB）与 .txt/.md（100KB），导出 PDF/DOCX 简报

## 适用场景

- 接单前把模糊客户消息整理为可评审的项目简报
- 自动发现需求中的矛盾点并生成向客户确认的问题清单
- 分析邮件或上传的需求文档并导出交付物清单

## 场景标签

`AI 助手` `文档解析` · 领域:对话与助手

## 证据(README 行号)

> L11: BriefReady is an AI-powered client requirement analysis platform built with React, Flask, and Google Gemini. It tur
> L25: - **Evidence-Based Verification**: Deterministic Python + Pydantic v2 checks verify that Confirmed, Unclear, and Va

## 星数曲线

```mermaid
xychart-beta
    title "vishalvivek14332-source/Brief-Ready 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0c20bdab180f` · [字段定义](../../DATASET.md)*
