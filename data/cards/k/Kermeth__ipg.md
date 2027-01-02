# Kermeth/ipg

⭐ 11 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Kermeth/ipg) · 个人维护

**本地优先的长篇角色扮演桌面应用：带见证人范围记忆**

用语言模型玩角色扮演故事的桌面应用（Go/Svelte，Wails 3 构建）。应用自行把剧情抽取为带重要性、时间、地点与见证人的事件，回复前按全文检索（SQLite FTS5）加可选向量相似度召回事件，并按重要度、持久度与时间重排，使长剧情适配小上下文；角色只知道自己见证的事件。支持任意 OpenAI 兼容服务器或 KoboldCpp，可导入 SillyTavern 角色卡、World Info 与预设。Windows 提供安装包，Linux 需源码构建；不含模型，需自备模型服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 见证人范围记忆：角色仅复述其见证的事件
- 事件抽取+FTS5/向量召回+倒数排名融合的记忆管线
- 内置地图、故事时钟、状态跟踪与 2d6 骰子（应用掷骰）
- 支持 SillyTavern 角色卡/lorebook/预设导入，数据存于单个 SQLite 文件

## 适用场景

- 用本地模型跑长篇角色扮演剧情并保持前后一致
- 导入既有 SillyTavern 角色卡开玩
- 希望剧情数据不出本机、无账号无遥测的玩法

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: ipg is a desktop app for playing stories with characters run by a language model. You make a
> L12: - **Bring your own model.** It works with any OpenAI-compatible server, local or hosted. It was
> L80: As you play, the app turns the story into short events: what happened, how much it matters and

## 星数曲线

```mermaid
xychart-beta
    title "Kermeth/ipg 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 12
    line [4, 6, 8, 11, 11]
```

2026-12-26 4 → 2027-01-02 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `52722bb5678b` · [字段定义](../../DATASET.md)*
