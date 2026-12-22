# alfadur7/llm-wiki-newsroom

⭐ 180 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/alfadur7/llm-wiki-newsroom) · [官网](https://alfadur7.github.io/llm-wiki-newsroom/) · 个人维护

**多智能体新闻编辑部框架：把文档转成自维护的交叉链接 Markdown wiki**

以五个角色（Reporter/Columnist/Copy Editor/Desk/Editor-in-Chief）组织的多智能体知识生产线：将 raw/ 目录下的文章、PDF 等文档摄入为交叉引用的 wiki 页面，写作与评审由不同 agent 承担，发布前须同时通过确定性 lint 与六视角定性评审。含 meta loop（写作规则自我修订）、reground loop（已发布页面回流防过期）、交互式知识图谱与 Memex 式联想发现。本地运行、无 API key 依赖（Python 工具部分），Claude Code 为主要宿主 agent，Codex/Gemini CLI 仅支持基础流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 写作者与评审者分离的双门发布机制（lint + 六视角评审）
- Meta loop：重复错误自动转化为写作规则修订提案
- 级联更新：新文档摄入时刷新引用同一实体的既有页面（约 10-15 页）
- 交互式知识图谱与 Memex 式联想发现（/wiki-discover、/wiki-trail）

## 适用场景

- 把积累的文章和 PDF 整理成可检索的交叉引用知识库
- 对 AI 生成的知识页面做独立评审与矛盾追踪
- 为本地研究笔记构建关联探索与阅读轨迹

## 场景标签

`多智能体` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A multi-agent AI knowledge base run by a five-role "newsroom" — open-source, local-first, no vendor lock-in.** Dro
> L79: |**Claude Code** (primary)|`CLAUDE.md` + `.claude/commands/`|All 9 slash commands + advanced features (cascading up

## 星数曲线

```mermaid
xychart-beta
    title "alfadur7/llm-wiki-newsroom 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-22"]
    y-axis "stars" 175 --> 181
    line [176, 177, 178, 179, 180, 180]
```

2026-11-23 176 → 2026-12-22 180（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1d034532bdd5` · [字段定义](../../DATASET.md)*
