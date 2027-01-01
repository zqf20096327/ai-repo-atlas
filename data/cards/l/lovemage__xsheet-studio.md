# lovemage/xsheet-studio

⭐ 42 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lovemage/xsheet-studio) · 个人维护 · 中文 README

**网页标注驱动的 AI Agent 人机协作审阅工具，附赛璐珞动画编辑器**

NoteBridge 提供一个本地网页看板：AI Agent 将图片、提示词、影片、定稿放上同一页，用户在画面上框选并写注记，按下结束注记后 Agent 通过 board.py wait 读取每条注记的段落、文件、秒数与框选范围并修改，改后网页显示新版，内容变动会使旧通过记录自动失效。分影片版与游戏版两个流程，另含 XSheet Studio 赛璐珞动画编辑器。两个 NoteBridge 仅需 Python 3.9 以上，网页只监听 127.0.0.1，不上传内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注记结构化输出：段落编号、文件、秒数、框选坐标
- Agent 唤醒机制：wait 指令支持背景执行/超时轮询/手动 status 三种接法
- 通过状态追踪：内容变动自动使旧通过失效
- 同一仓库含 XSheet Studio 赛璐珞动画编辑器（角色、光线、对嘴可调）

## 适用场景

- 与 Agent 协作制作短片、动画、Vlog 时在网页上直接标注修改点
- 与 Agent 协作开发网页游戏原型，按计划→画面→制作→定稿流程审阅
- 用 AI 静态图制作可精细调整的赛璐珞动画

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: **在一個網頁上看圖、寫註記，AI Agent 自己醒來修改。**
> L48: 兩個 NoteBridge 只需要 Python 3.9 以上，不用安裝其他套件。影片版和遊戲版的網頁相同，差別在步驟和教 Agent 的說明。
> L65: - Claude Code：放在 `.claude/skills/`（上面的指令已經放好），它會自動讀到。

## 星数曲线

```mermaid
xychart-beta
    title "lovemage/xsheet-studio 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-31 42 → 2027-01-01 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `559c6770448b` · [字段定义](../../DATASET.md)*
