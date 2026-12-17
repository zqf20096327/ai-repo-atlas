# coordinate-lab/qifei-proposal-skill

⭐ 140 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/coordinate-lab/qifei-proposal-skill) · 组织维护 · 中文 README

**给 AI Agent 用的提案生产与演播 Skill：从想法到可上台演示**

一套安装到 AI Agent（Codex 等）中的提案生产 Skill 套件：从决策访谈开始，建立母稿工作台、视觉校准、逐页生产、框选评论评审、Owner 门禁确认，最终交付 PDF/PPTX 及可选的单文件离线 HTML 讲解台（分层动效、双语、双屏提词）。脚本层承担硬门禁：批准人校验、上屏文字逐行比对、配色审计、静页节奏扫描。另提供 deck_makeover（Lite）路线，从已有 .pptx/.pdf 升维。不绑定特定模型，doctor.py 按本机能力自动定档；仅限非商业用途。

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

- 母稿工作台+框选评审+三层记忆库的受控生产链，每道批准绑定对象与截图哈希
- 脚本硬门禁：批准只认 Owner、上屏文字逐行比对、配色审计与静页节奏扫描
- 可选编译单文件 100% 离线 HTML 讲解台：分层动效、双语、双屏投屏、3D 展厅
- 不绑定特定模型，doctor.py 按能力档位（codex_full/api_full/local_production/content_only）定档

## 适用场景

- 从零或从标书资料做一份可上台演示的商业提案
- 把已有的丑 PPT/PDF 按同一套门禁标准升维重塑
- 需要带讲稿、双屏提词与分层动效的离线演播交付
- 团队沉淀 Owner 偏好与方法论到跨项目记忆库

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8:  一套给 AI Agent 用的提案生产与演播系统：策略、母稿、视觉、评审、交付与离线 HTML 讲解台，每一步都有人拍板、有脚本把关。
> L86: **Proposal Skill V2 管的是整条链路**：理解资料、建立观点、写成母稿、锁定视觉语言、逐页生产、吸收评论、核对交付，以及在定稿之后把方案编译成可直接上台投屏的**离线 HTML 讲解台**。Agent 负责推进，
> L250: 默认安装到 `~/.codex/skills`（已有同名目录会安全中止，确认覆盖加 `--force`）。重启 Agent 后调用 `$qifei-proposal-v2`（或 `/qifei-proposal-v2`）。

## 星数曲线

```mermaid
xychart-beta
    title "coordinate-lab/qifei-proposal-skill 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 138 --> 141
    line [139, 140]
```

2026-12-16 139 → 2026-12-17 140（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a8bfb88c809b` · [字段定义](../../DATASET.md)*
