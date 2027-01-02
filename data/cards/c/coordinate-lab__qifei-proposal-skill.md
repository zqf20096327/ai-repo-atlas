# coordinate-lab/qifei-proposal-skill

⭐ 145 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/coordinate-lab/qifei-proposal-skill) · 组织维护 · 中文 README

**给 AI Agent 用的商业提案生产与离线 HTML 演播系统**

一套安装在 AI Agent（如 Codex/Claude Code 类）上的提案生产 Skill 套件：从决策访谈、母稿工作台、视觉方向校准、逐页生产到框选评审，每道门禁由 Owner 拍板、脚本校验（批准绑定对象与截图哈希，Agent 不能自行批准）。支持从零制作（full_deck）与已有 PPT/PDF 升维（Lite 路线）三种任务规模，交付离线单文件 HTML 讲解台、可改版 HTML、增强型 PPTX 与 PDF 四种形态。默认仅限个人学习与非商业用途，商用需联系作者授权。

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

- 母稿工作台、框选设计评审与三层提案记忆库的协作闭环
- 脚本硬门禁：上屏文字逐行比对、版面实测、配色审美审计
- 四种交付物：离线双屏讲解台 HTML、可改版 HTML、增强型 PPTX、矢量 PDF
- 按本机能力自动定档（codex_full/api_full/local_production/content_only），不绑定特定模型

## 适用场景

- 从一个想法走完整 8 步链路产出商业提案
- 把已有的 PPT/PDF 升维成带分层动效的离线 HTML 讲解台
- 提案团队中 Agent 改稿、Owner 逐章确认与评论闭环协作
- 上台演讲时用双屏投屏、双语讲稿与计时器控制节奏

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8:  一套给 AI Agent 用的提案生产与演播系统：策略、母稿、视觉、评审、交付与离线 HTML 讲解台，每一步都有人拍板、有脚本把关。
> L35: 大多数 PPT Skill 只优化最后一步：把已有文字塞进模板。**Proposal Skill V2 管的是整条链路**：理解资料、建立观点、写成母稿、锁定视觉语言、逐页生产、吸收评论、核对交付，以及在定稿之后把方案编译成可直接
> L234: 不绑定特定模型或订阅。`doctor.py` 按真实可用能力自动定档，缺项明确列出补齐办法，绝不静默降级：

## 星数曲线

```mermaid
xychart-beta
    title "coordinate-lab/qifei-proposal-skill 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 138 --> 146
    line [139, 140, 142, 143, 142, 143, 144, 145, 145]
```

2026-12-16 139 → 2027-01-02 145（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `461b5fe69b65` · [字段定义](../../DATASET.md)*
