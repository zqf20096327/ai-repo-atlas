# miragecoa/AI-Cubby

⭐ 393 · Vue · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/miragecoa/AI-Cubby) · 个人维护 · 中文 README

**本地优先桌面工具：自动记录打开过的文件并用 AI 打标签**

Electron + Vue 3 构建的 Windows 桌面应用，后台静默记录用户打开的文件、桌面快捷方式与启动的程序，统计打开次数、运行时长等使用数据，提供全文检索、标签系统、多档案隔离与托盘常驻。数据全部存于本地 SQLite。AI 自动分类与自然语言搜索标注为即将推出；现已支持将 Codex/Antigravity 等本地 AI 助手通过 MCP 接入，可查询使用记录、批量整理条目（单批最多 50 项，删除进应用内回收站）。提供便携版 zip 与源码构建，仅支持 Windows 10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静默记录打开过的文件、桌面快捷方式与启动进程，零配置
- 使用统计：打开次数、总运行时长、实时计时、最近打开时间
- 可接入本地 AI 助手（MCP），支持查询与批量创建/编辑/删除条目
- 数据 100% 本地存储，文件监控用 fs.watch，进程检测用 WMI 事件订阅

## 适用场景

- 把散乱的桌面文件拖进一个文件夹统一索引检索
- 找回以前用过但记不住名字的工具和文件
- 统计游戏和应用的使用时长
- 让本地 AI 助手代为整理和打标签资源库

## 场景标签

 · 领域:效率工具/文件管理

## 证据(README 行号)

> L43: So before AI fully takes over, AI Cubby's core identity is a **usage history recorder** — the kind of tool that get
> L67: ### 3. AI features (coming soon)
> L129: Keep discovery selected on first launch, or enable it in **Settings → AI assistants**. In a new local Codex or Ant

## 星数曲线

```mermaid
xychart-beta
    title "miragecoa/AI-Cubby 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 382 --> 394
    line [383, 384, 385, 386, 387, 386, 387, 389, 390, 391, 393, 392, 393, 393]
```

2026-11-29 383 → 2026-12-28 393（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `072bb01849e6` · [字段定义](../../DATASET.md)*
