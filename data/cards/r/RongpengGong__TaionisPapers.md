# RongpengGong/TaionisPapers

⭐ 6 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/RongpengGong/TaionisPapers) · 个人维护 · 中文 README

**本地文献管理软件：并排读 PDF、存证据、核对引用、AI 协作**

面向 macOS 和 Windows 的本地科研文献库桌面应用，由 Rust 和 Tauri 构建并自带本地 Python 服务。核心功能包括：双 PDF 并排阅读、带页码的证据摘录、引用逐句核对、知识地图与项目组织、全文翻译对照、多来源文献追踪（OpenAlex/PubMed/bioRxiv/medRxiv）。AI 部分提供智能体小队、会议室讨论、工作台操作单确认机制，用户需自行连接 ChatGPT/Claude 订阅或各服务商 API。数据存为 Markdown 与 SQLite，可用 Obsidian 打开；提供手机端配对同步。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两篇 PDF 并排阅读，摘录带页码可定位原文
- 稿件引用逐句核对：支持/部分支持/未找到依据/相反
- 智能体小队、会议室与工作台三种 AI 协作形态，改动前列操作单待确认
- 资料以 Markdown 与 SQLite 本地保存，兼容 Obsidian

## 适用场景

- 组会前让 Agent 找出结论不一致的研究并逐条回原文核对
- 写稿时逐句核对手稿引用是否有原文支撑
- 追踪某个研究缺口的新文献并按 AI 评分排序阅读优先级

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **在自己的电脑上读论文、整理证据、核对引用。** Taionis Papers 是一款适用于 macOS 和 Windows 的本地文献管理软件。两篇 PDF 可以并排读，摘录能带着页码存到同一个研究问题下。写稿时，点开一条引用就
> L141: |**智能体小队** · 需要一份有出处的交付物|在会议室首页选「交给小队写报告」。指定课题综述、证据核对或新文献分诊。队长拆任务，成员检索和精读，质疑员检查结论。你可以给不同角色选模型、设置预算、查看进度，再决定采纳哪些提议。
> L176: - **模型与费用。** 可连接支持的 ChatGPT、Claude、Antigravity 订阅，或使用 DeepSeek、OpenAI、Anthropic 等 API 和兼容端点。使用远程模型或翻译服务时，相关文本或图片会发

## 星数曲线

```mermaid
xychart-beta
    title "RongpengGong/TaionisPapers 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-24 5 → 2027-01-02 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `523c80b89101` · [字段定义](../../DATASET.md)*
