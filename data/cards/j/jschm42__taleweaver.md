# jschm42/taleweaver

⭐ 31 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/jschm42/taleweaver) · 个人维护

**面向玩家的本地优先 AI 互动小说引擎，结合确定性规则与 LLM 叙事**

本地自托管的互动小说引擎：以两遍架构把游戏机制与叙事分离——Pass 1 由本地 RPG 引擎校验移动、门锁、骰子与 Python 事件脚本，Pass 2 由 LLM 把校验后的状态变化转为叙述、NPC 对话与漫画式面板。功能含卡牌战术战斗、自主移动与记忆的 NPC、拓扑地图、内置卡牌骰子决斗 TaleClash（200 张卡、5 套起始牌组）、可视化创作工坊、沙盒 AST Python 脚本、双层校验（图可达性审计 + LLM 情节漏洞检测）。提供 agent skills（npx taleweaver-skills）与内置 MCP 端点供编程 agent 创作/编辑冒险。README 声明 MIT 许可，通过 git clone 脚本或 Docker 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 2-Pass 循环：规则与状态先行校验，LLM 叙事随后生成
- Agent Skills 与内置 MCP 端点，支持 Claude Code/Cursor/Antigravity 创作冒险
- TaleClash 卡牌骰子决斗：200 张核心卡、.cardz/.deckz 分享格式
- 沙盒 AST Python 事件脚本（on_enter_scene / on_interact）

## 适用场景

- 在家自托管跑 AI 文字冒险游戏
- 用编程 agent 从提示词生成并导入完整冒险模组
- 给社区创作并分享卡牌牌组与冒险模块

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: An open-source, local-first interactive fiction engine combining adaptive AI storytelling with deterministic Python 
> L46: **TaleWeaver separates mechanics from prose via a strict 2-pass architecture:**
> L94: TaleWeaver ships two ways for coding agents to design, modify, and package complete adventures from the terminal or

## 星数曲线

```mermaid
xychart-beta
    title "jschm42/taleweaver 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-12", "2026-12-24"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-25 29 → 2026-12-24 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `36be9dd82e55` · [字段定义](../../DATASET.md)*
