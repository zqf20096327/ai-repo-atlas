# lovemage/xsheet-studio

⭐ 42 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lovemage/xsheet-studio) · 个人维护 · 中文 README

**给影视/游戏创作者的 Agent 审稿网页，注记驱动修改**

仓库含两个可分开使用的工具：h-link 是本地审稿网页，AI Agent 把分段作品（图片、提示词、影片、游戏画面）放上页面，用户在画面上框选并写注记，按下「结束注记」后 Agent 通过 board.py wait 读取注记对应段落与坐标进行修改，并支持通过/失效状态记录；XSheet Studio 是赛璐珞动画编辑器，可将 AI 生成的静态图精细调整角色、光线、走位与对嘴并导出 MP4。以 Claude Code skill 形式分发，也支持其他读取 SKILL.md 的 Agent，网页仅运行在 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注记→Agent 自动唤醒修改的 human-in-the-loop 流程，等待期不消耗 token
- h-link 分影片版与游戏版，覆盖分镜/提示词/定稿或计划/画面/制作流程
- XSheet Studio 编辑静态图成赛璐珞动画并导出 MP4
- 界面支持繁体、简体中文与英文，网页仅在本机 127.0.0.1 运行

## 适用场景

- 让 AI Agent 做影片时逐段确认分镜、提示词与成品
- 对照游戏画面与视觉草稿，直接在画面上标注要改的 UI
- 用 AI 静态图制作角色说话、走位的 2D 动画

## 场景标签

 · 领域:影视/游戏创作的 AI Agent 协作工具

## 证据(README 行号)

> L14: - **h-link** 是用來審稿與溝通的網頁。AI Agent 把作品放上來後，你在畫面上寫註記，它讀完就會動手修改。
> L105: - Claude Code：影片版和遊戲版放在專案的 `.claude/skills/` 裡（上面的 `git clone` 指令已經放好），Claude Code 會自動讀取。如果你是下載 ZIP，解壓縮後會得到 `h-lin

## 星数曲线

```mermaid
xychart-beta
    title "lovemage/xsheet-studio 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-31 42 → 2027-01-02 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `aa19c46f7d3e` · [字段定义](../../DATASET.md)*
