# glostars-net/rnd-report

⭐ 4 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/glostars-net/rnd-report) · [官网](https://glostars.net) · 组织维护

**给 coding agent 用的技能：一句话需求生成研究型提案 PDF**

一个以 SKILL.md 分发的 agent 技能，兼容 Claude Code 插件与 skills CLI。流程为访谈提问→带日期来源的调研（每个论断标注验证级别）→构建计划→截图/HTML comp→排版输出 20-50 页 PDF、Markdown 副本与调研档案。预算数字由明细行计算而非手填；脚本检查目录链接、占位符与过期数字，并用第二 PDF 引擎渲染复核。构建 PDF 需 Python 3.9+（pypdf/Pillow）与 Chrome/Chromium/Edge，截图需 Node 18+ 与 Playwright，调研依赖 agent 自带的联网搜索工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐题访谈生成 brief.md，含推荐答案与商业条款确认
- 调研档案中每条论断标注 [V]/[V~]/[S]/[I]/[J]/[GAP] 并附日期来源
- build_order.py 校验任务依赖并输出关键路径，预算由明细自动合计
- 脚本化质量门：目录链接、占位符、双引擎渲染复核

## 适用场景

- 为董事会/投资人快速产出软件或网站提案 PDF
- 撰写 R&D 与可行性报告、业务案例、RFP 回复
- 从现有项目截图与设计系统生成产品展示页

## 场景标签

`AI 写作` `科研工具` · 领域:内容生成

## 证据(README 行号)

> L3: **Turn a one-line brief into a researched, designed, board-ready proposal PDF.**
> L5: An open-source agent skill for Claude Code, Codex, Cursor, Gemini CLI and any agent that reads `SKILL.md`.
> L149: ```text

## 星数曲线

```mermaid
xychart-beta
    title "glostars-net/rnd-report 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `cd54aade0d01` · [字段定义](../../DATASET.md)*
