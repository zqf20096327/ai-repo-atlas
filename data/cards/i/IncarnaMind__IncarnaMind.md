# IncarnaMind/IncarnaMind

⭐ 863 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/IncarnaMind/IncarnaMind) · 个人维护 · 中文 README

**桌面知识库应用：核对 AI 生成内容与本地文件逐句溯源**

面向 macOS/Windows/Linux 的开源桌面应用，将用户本地文件（PDF/Word/Excel 等）、AI 产出物与会议记录统一为一个可检索的 Library。核心机制是一键 Check：把 Claude Code、Codex 等 agent 写入的 Note 逐句、逐数字对照本地文件核验，标记需查看处并定位到来源页；另有版本列表、Word 导入导出、本地会议转写。不要求注册账号，模型由外接 agent 或自有计划/密钥提供；alpha 阶段测试构建未签名，Intel Mac 不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐句、逐数字对照本地文件核验 AI 写入内容，引用可一键定位到页面
- 接入 Claude Code/Codex/OpenCode 等已有 agent，或使用自有 ChatGPT 计划/密钥/本地模型
- 会议在本机转写，生成标注说话人的 Note
- 每个条目带版本列表与逐词对比，可回退

## 适用场景

- 让 Claude Code 基于本地文档写备忘录并逐句核验出处
- 把 PDF、会议记录与 AI 笔记集中在一处检索管理
- 导出带批注或脚注的 Word 交付件

## 场景标签

`AI 助手` `文档问答` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5:  The artifact layer for any agent: what your AI writes, checked against your files.
> L62: |**One Check for every item**|One press checks a Note, page, deck, workbook, Word file, PDF, saved web page or AI r
> L64: |**Meetings**|Record a call and transcribe it on your computer, with a live transcript and a Note that cites who sa

## 星数曲线

```mermaid
xychart-beta
    title "IncarnaMind/IncarnaMind 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-28", "2027-01-02"]
    y-axis "stars" 860 --> 865
    line [862, 863, 862, 861, 862, 863, 864, 864]
```

2026-12-04 862 → 2027-01-02 864（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `68ec35ef006d` · [字段定义](../../DATASET.md)*
