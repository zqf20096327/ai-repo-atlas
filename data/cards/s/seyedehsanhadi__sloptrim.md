# seyedehsanhadi/sloptrim

⭐ 462 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/seyedehsanhadi/sloptrim) · 个人维护

**本地检测 AI 写作模式并打分的 agent 插件**

以命令行工具与 agent 插件形式运行的本地检测器：对通过文件编辑工具保存的散文文件提取文本（支持 .docx、.pptx、OpenDocument、.epub、.ipynb、LaTeX 等 20 种格式），按 71 种已记录模式计算 0–100 分，分数超阈值时提示修正被标记片段。仅用 Python 标准库，无网络调用、无模型、不上传文本；仅处理散文，不评分代码。hook 在 Claude Code 保存时触发，其他 agent 可经 /sloptrim init 写入契约。README 声明其非作者身份分类器，不能可靠判定是否由模型生成。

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

- 71 种模式的本地打分（0–100，五档分级），仅 Python 标准库、无网络无模型
- 支持 20 种格式的文本提取，包括 .docx/.pptx/.xlsx/ODF/.epub/.ipynb/LaTeX
- 作为 Claude Code 插件在保存时触发，兼容 Codex、Cursor 等其他 agent
- 提供公开匹配基准：五个 30 人/30 机样本组的 ROC-AUC 0.736–0.943

## 适用场景

- 在 Claude Code 中保存文档时自动检测 AI 写作痕迹并要求修改
- 用 /sloptrim check 对单个文件打分并列出命中的模式
- 在无网络环境下本地审计 agent 产出的散文文本

## 场景标签

 · 领域:开发者工具/文本检测

## 证据(README 行号)

> L3: **A local detector for AI-writing patterns. It scores the first 262,144 characters of extracted
> L6: Python standard library only, no network, no model. Prose only, never code.
> L60: The score is 0-100 against 71 documented patterns. 62 of them have a detector; the

## 星数曲线

```mermaid
xychart-beta
    title "seyedehsanhadi/sloptrim 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 438 --> 464
    line [440, 442, 444, 449, 451, 452, 453, 452, 453, 455, 456, 459, 458, 459, 462, 462]
```

2026-12-03 440 → 2027-01-01 462（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `be83f3e94b33` · [字段定义](../../DATASET.md)*
