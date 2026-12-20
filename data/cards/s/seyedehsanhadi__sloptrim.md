# seyedehsanhadi/sloptrim

⭐ 456 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/seyedehsanhadi/sloptrim) · 个人维护

**本地检测 AI 写作痕迹的 CLI 与 agent 插件，对保存的散文打分**

以命令行工具和编码 agent 插件形式运行的 AI 写作模式检测器：对经受支持的文件编辑工具保存的文件提取散文并打 0-100 分（71 种模式、62 种有检测器），高于阈值时提示修改标记片段。仅用 Python 标准库，不联网、不用模型，支持 20 种格式（docx/pptx/epub 等），只处理散文不处理代码。需 Node 运行 hooks、Python 3.9+；长 Markdown 与正式文体可能误判，不能当作作者归属判定。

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

- 71 种文档化模式、62 种带检测器的 0-100 打分，五档分级
- 支持 20 种格式（.docx/.pptx/.xlsx/OpenDocument/.epub/.ipynb/LaTeX）
- 仅 Python 标准库，无网络、无模型，文本不离开本机
- 在公开 matched benchmark 上报告 ROC-AUC 0.783–0.943

## 适用场景

- 让 Claude Code 在保存散文文件时自动检测 AI 写作模式并提示修改
- 用 /sloptrim check 对单个文档打分并指出命中的模式
- 在其他编码 agent 中通过写入 AGENTS.md/Cursor 规则启用写作契约

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **A local detector for AI-writing patterns. It scores the first 262,144 characters of extracted
> L60: The score is 0-100 against 71 documented patterns. 62 of them have a detector; the
> L69: |Runs in|Claude Code, on save. Other agents via `/sloptrim init`, which writes the contract to `AGENTS.md`, and `.c

## 星数曲线

```mermaid
xychart-beta
    title "seyedehsanhadi/sloptrim 星数(近 18 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 425 --> 458
    line [427, 428, 429, 432, 435, 436, 438, 440, 442, 444, 449, 451, 452, 453, 452, 453, 455, 456]
```

2026-11-21 427 → 2026-12-20 456（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `b0ca21ff3b2d` · [字段定义](../../DATASET.md)*
