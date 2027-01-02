# leo123-tto/case-board

⭐ 72 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/leo123-tto/case-board) · [官网](https://lawtools.top/?utm_source=github&utm_medium=repo&utm_campaign=caseboard) · 个人维护 · 中文 README

**给中国律师的本地优先案件管理桌面应用与法律 AI 工作台**

面向中国民商事诉讼与执行律师的桌面案件管理软件：读取本地案件文件夹（只读不动原件），自动抽取案号、法院、案由、标的额与关键节点，汇总开庭、举证、保全续封等期限提醒；LLM 全局抽输出结构化案件字段 JSON 与案件分析报告，另有案件 AI 助手、类案检索文书生成与法律计算工具箱。本仓库仅保存 0.4.x 历史源码（Tauri 2 + React 19 + Rust，PolyForm Noncommercial 1.0.0，0.4 安装包已停止分发）；0.5/0.6 起为闭源免费桌面软件，安装包在 lawtools.top 下载。云端推理（如 DeepSeek）、OCR 与法律数据库按 BYOK 由用户自备账号付费。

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

- 只读访问本地案件文件夹，不动原始文件，索引存本机
- LLM 全局抽输出结构化案件字段 JSON 与案件分析报告，人工修改字段受保护
- 11 档审理与执行状态机，开庭/保全续封/分期到期自动提取并置顶提醒
- BYOK 接入 DeepSeek、自定义接口或自部署模型

## 适用场景

- 取代 Excel 手填案件登记表，自动从传票裁定提取期限并提醒
- 把案件文件夹拖进看板，AI 确认案情、定位争议焦点、检索法规与类案
- AI 起草文书后所见即所得编辑并导出 Word
- 执行案件聚合被执行人信息并生成风险提示报告

## 场景标签

`AI 助手` `文档解析` · 领域:对话与助手

## 证据(README 行号)

> L35: **案件看板 CaseBoard** 是由一线民商事诉讼与执行律师为自己和同行打造的**本地优先（Local-First）律师案件管理软件与法律 AI 办案工作台**，目标很直接：**取代纯靠手填的 Excel 案件登记表，让 A
> L69: |**LLM 全局抽**|在上下文预算内汇总全案文字与 OCR 结果，输出结构化案件字段 JSON 与律师助理视角案件分析报告；人工修改的字段受保护不被下次覆盖|
> L105: - **Three core workflows (v0.5 / v0.6 "Caseboard New", currently v0.6.0)**: End-to-end litigation & enforcement tr

## 星数曲线

```mermaid
xychart-beta
    title "leo123-tto/case-board 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 61 --> 73
    line [62, 63, 64, 65, 66, 72, 72]
```

2026-12-03 62 → 2027-01-02 72（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `16559ac989c0` · [字段定义](../../DATASET.md)*
