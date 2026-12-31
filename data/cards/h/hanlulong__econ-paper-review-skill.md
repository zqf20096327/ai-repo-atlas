# hanlulong/econ-paper-review-skill

⭐ 49 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/hanlulong/econ-paper-review-skill) · [官网](https://openecon.ai) · 个人维护 · 中文 README

**给经济学论文生成审稿报告与修改计划的 Claude Code/Codex 技能**

以 agent skill 形式安装到 Claude Code 或 Codex 的经济学论文审稿工具：读取稿件后按期刊审稿流程核查可验证内容（识别策略、表格、证明、数字、参考文献、写作），输出含审稿报告、逐条评论（最多 100 条实质评论加 30 条编辑评论）与按 P0/P1/P2 分级的修改计划的 PDF 与 Markdown 报告。内置多轮 AI 校验环节比对评论与原文及引用文献（样例中约 60 处修正），README 明确要求用户自行核对引用与数字。运行需 git、Python 3.10+，审 PDF 需 Poppler，扫描件需 Tesseract；完整审稿常需 30 分钟以上。许可证为 PolyForm Noncommercial，限非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成专业排版的审稿报告 PDF、Markdown 评论与分级修改计划（P0/P1/P2）
- 内置 AI 校验环节：多个 checker 比对评论与稿件及引用文献
- 支持中文、日文、韩文论文，报告以英文输出并引用原文
- 提供 /econ-review 与 $econ-review 显式调用及插件安装方式

## 适用场景

- 投稿前给自己论文做一轮预审稿，识别最大投稿风险
- 把生成的修改计划直接交给 agent 执行修订
- 下一轮审稿核验上一轮修改是否落实

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: An add-on (agent skill) for Claude Code and Codex. Install it by pasting one prompt into either, then ask for a revi
> L21: `econ-review` reads your paper the way a careful journal referee would: first it works out what you are claiming an
> L30: - **`reports/`** — the same reports as Markdown. The revision plan is a prioritized to-do list written to be handed

## 星数曲线

```mermaid
xychart-beta
    title "hanlulong/econ-paper-review-skill 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-24", "2026-12-31"]
    y-axis "stars" 38 --> 50
    line [39, 41, 42, 43, 44, 45, 46, 48, 49]
```

2026-12-02 39 → 2026-12-31 49（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1518af742405` · [字段定义](../../DATASET.md)*
