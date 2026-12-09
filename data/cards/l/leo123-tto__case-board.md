# leo123-tto/case-board

⭐ 62 · Rust · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/leo123-tto/case-board) · [官网](https://lawtools.top/?utm_source=github&utm_medium=repo&utm_campaign=caseboard) · 个人维护 · 中文 README

**面向律师的本地案件管理与法律 AI 办案桌面工作台**

由民商事律师开发的桌面应用（Tauri 2 + React 19 + Rust + SQLite），读取本地案件文件夹，自动抽取案号、法院、案由、标的额与关键节点，提供开庭/保全/上诉期限提醒、11 档诉讼与执行状态看板、法律计算工具箱。LLM 部分对全案文字与 OCR 结果做全局抽取，输出结构化案件字段 JSON 与案件分析报告，支持案件 AI 助手、类案检索文书生成与 Word 导出。原始文件只读不动；BYOK 模式由用户自填 DeepSeek 等服务商账号。本仓库保留 0.4.x 源码（PolyForm Noncommercial），0.5 起为闭源免费下载的桌面软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从本地案卷只读抽取案号、法院、期限并置顶提醒
- LLM 全局抽输出结构化案件字段 JSON 与分析报告，人工修改字段受保护
- BYOK 自备 DeepSeek / 自定义接口 / 自部署模型，不设平台积分池
- 11 档审理与执行状态机，覆盖仲裁→一审→二审→再审→执行

## 适用场景

- 用看板替代 Excel 手填案件登记表并追踪开庭保全期限
- 让 AI 读真实案卷文件夹定位争议焦点、检索法规与类案
- 生成类案检索分析文书并导出 Word
- 接入元典查询被执行人信息并生成风险提示报告

## 场景标签

`AI 助手` `文档解析` · 领域:对话与助手

## 证据(README 行号)

> L35: **案件看板 CaseBoard** 是由一线民商事诉讼与执行律师为自己和同行打造的**本地优先（Local-First）律师案件管理软件与法律 AI 办案工作台**，目标很直接：**取代纯靠手填的 Excel 案件登记表，让 A
> L69: |**LLM 全局抽**|在上下文预算内汇总全案文字与 OCR 结果，输出结构化案件字段 JSON 与律师助理视角案件分析报告；人工修改的字段受保护不被下次覆盖|
> L105: - **Three core workflows (v0.5 "CaseBoard New")**: End-to-end litigation & enforcement tracking (hearings, deadlin

## 星数曲线

```mermaid
xychart-beta
    title "leo123-tto/case-board 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-22", "2026-11-27", "2026-11-29", "2026-12-09"]
    y-axis "stars" 55 --> 63
    line [56, 58, 59, 58, 60, 61, 62, 62]
```

2026-11-10 56 → 2026-12-09 62（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5164cb481ec5` · [字段定义](../../DATASET.md)*
