# zenstory-ai/oh-story

⭐ 9,742 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/zenstory-ai/oh-story) · [官网](https://zenstory.ai/zh/oh-story) · 组织维护 · 中文 README

**装进编程 Agent 的网文写作 skill 包，覆盖扫榜到成稿**

以 14 个 skill 形式装入 Claude Code、Codex CLI 等 7 款编程 Agent 的网文写作流程包，复用宿主工具的模型。流程覆盖扫榜选材、拆解爆款、大纲细纲、长短篇正文写作、去 AI 味改稿与封面生成；用文件系统保存设定、大纲与追踪状态（伏笔清单、角色状态、作者真相/读者已知双时间线），跨会话续写不丢上下文。内置 62 份题材包，本地脚本做句式与一致性检查。零依赖 Node.js 18+，Python 3 仅拆文关系图为可选。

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

- 14 个 skill 覆盖扫榜、拆文、大纲细纲、长短篇连载、去 AI 味与封面生成
- 文件系统当记忆：追踪状态存 _tracking-state.json，压缩上下文后可接着写
- 62 份五段题材包（38 长篇 + 24 短篇），适配起点/番茄/晋江/七猫/刺猬猫等平台
- 适配 7 款编程 Agent，核心检查基于零依赖 Node.js 18+

## 适用场景

- 开新书前扫榜摸题材风口、拆解爆款结构与写法
- 长篇连载中保持伏笔、角色状态与前后一致
- 把已有旧稿导入后接着续写
- 改掉正文里总结腔等 AI 味重的段落

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3:  网文写作 skill 包：扫榜、拆文、写作、去AI味、封面图一套流程，装进你正在用的编程 Agent。
> L24: Oh Story 覆盖长篇与短篇网文全流程：**扫榜选材 → 拆解爆款 → 搭大纲写正文 → 去AI味 → 生成封面图**。它以 14 个 skill 的形式装进你正在用的编程 Agent，直接复用该工具的模型。
> L28: - **零依赖 Node.js 18+ 运行时，适配 7 款编程 Agent** — Claude Code · Codex CLI · Google Antigravity · OpenCode · ZCode · OpenCl

## 星数曲线

```mermaid
xychart-beta
    title "zenstory-ai/oh-story 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9631 --> 9752
    line [9641, 9680, 9742]
```

2026-12-21 9,641 → 2026-12-24 9,742（+101）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e40150418527` · [字段定义](../../DATASET.md)*
