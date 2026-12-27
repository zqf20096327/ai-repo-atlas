# joshspeagle/aparture

⭐ 20 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/joshspeagle/aparture) · [官网](https://joshspeagle.com/aparture/) · 个人维护

**面向研究者的 arXiv 每日论文筛选与简报生成工具**

以自然语言描述研究方向为输入，每次运行对当日 arXiv 论文进行过滤，全文阅读最匹配的论文并生成一份包含执行摘要、主题综合与论文卡片的简报；引用在渲染前与输入论文核验以防编造参考文献。用户可对误判记录反馈，工具据此提议修改研究画像。支持作为本地 Web 应用（Node.js，需自带 API key）或 Claude Code 中的 agent skill（仅需 Python 3.10+，用现有订阅）运行，原为作者个人管理 cs/stat/astro-ph 每日论文监控而建。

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

- 按自然语言研究画像每日筛选 arXiv 论文并生成简报
- 引用在渲染前与输入论文核验，防编造参考文献
- 反馈闭环：记录误判后提议修改研究画像
- 两种运行方式：本地 Web 应用或 Claude Code agent skill

## 适用场景

- 每天自动跟踪本领域新论文而不漏掉相关工作
- 在 Claude Code 中用一句指令生成 arXiv 简报
- 为个人研究工作流定制论文监控画像

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Aparture exists so a researcher can stop skimming the arXiv without worrying about missing relevant papers. You desc
> L5: Aparture renders a daily briefing with an executive summary, thematic synthesis, and claim-checked paper cards.
> L25: The skill in `.claude/skills/aparture/` needs Python 3.10 or later, access to `arxiv.org` and `oaipmh.arxiv.org`, a

## 星数曲线

```mermaid
xychart-beta
    title "joshspeagle/aparture 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-28 20 → 2026-12-27 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c8b662f8ea7a` · [字段定义](../../DATASET.md)*
