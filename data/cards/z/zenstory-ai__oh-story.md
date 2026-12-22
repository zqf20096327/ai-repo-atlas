# zenstory-ai/oh-story

⭐ 9,641 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zenstory-ai/oh-story) · [官网](https://zenstory.ai/zh/oh-story) · 组织维护 · 中文 README

**网文写作 Agent 技能包：扫榜拆文写作去AI味全流程**

以 14 个 skill 的形式装入编程 Agent（Claude Code、Codex CLI、Antigravity 等 7 款）的网文写作流程包，复用宿主工具的模型产出正文。覆盖扫榜选材、拆解爆款、大纲细纲、长/短篇连载写作、去AI味、封面生成全流程；用文件系统做记忆，追踪数据统一存于 _tracking-state.json，含「作者真相/读者已知」双时间线与伏笔清单；写前有细纲缺失与状态异常拦截，写后自动扫断章、大纲词漏入与 AI 腔。依赖零依赖 Node.js 18+，封面出图走 GPT-Image-2.6（Codex 内置额度/API）。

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

- 14 个 skill 覆盖扫榜→拆文→大纲→正文→去AI味→封面全流程
- 文件系统当记忆：状态卡、伏笔清单、双时间线自动维护
- 62 份五段题材包（38 长篇 + 24 短篇）按阶段分节读取
- 本地脚本扫描 AI 句式并按语境改稿，硬伤阻断/文风提示分级

## 适用场景

- 开新书前扫榜单摸题材与开篇切入点
- 导入已有连载书稿，接着写且防前后矛盾漏伏笔
- 把 AI 味重的段落改成具体对话与现场反应
- 拆解爆款小说抽成可复用的结构与技法报告

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  网文写作 skill 包：扫榜、拆文、写作、去AI味、封面图一套流程，装进你正在用的编程 Agent。
> L25: Oh Story 覆盖长篇与短篇网文全流程：**扫榜选材 → 拆解爆款 → 搭大纲写正文 → 去AI味 → 生成封面图**。它以 14 个 skill 的形式装进你正在用的编程 Agent，直接复用该工具的模型。
> L29: - **零依赖 Node.js 18+ 运行时，适配 7 款编程 Agent** — Claude Code · Codex CLI · Google Antigravity · OpenCode · ZCode · OpenCl

## 星数曲线

```mermaid
xychart-beta
    title "zenstory-ai/oh-story 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 9640 --> 9642
    line [9641, 9641]
```

2026-12-21 9,641 → 2026-12-22 9,641（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `24759f4a9f53` · [字段定义](../../DATASET.md)*
