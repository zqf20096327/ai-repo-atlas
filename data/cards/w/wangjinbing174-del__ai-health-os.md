# wangjinbing174-del/ai-health-os

⭐ 8 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/wangjinbing174-del/ai-health-os) · 个人维护 · 中文 README

**面向健身减脂人群的本地优先 AI 健康追踪与看板系统**

Local-First 的个人健康与减脂记录工具：核心是仅依赖 Python 标准库的 CLI（health_db.py），以 SQLite 为单一事实源，支持记录体重、腰围、饮食与训练，自动生成 Obsidian 友好的 Markdown 总览和本地交互式 HTML 看板。内置 AGENTS.md 协作规范，可搭配 Claude Code、Cursor 等 AI 助手实现发消息或餐照即自动估算营养并入库；另提供小米运动健康 CSV 导入、Excel 导出与数据库备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SQLite 单一事实源，核心 CLI 仅依赖 Python 标准库
- 内置 AGENTS.md 规范，AI 助手可对话/照片报餐并写入数据库
- 自动生成 Obsidian Markdown 总览与本地交互式 HTML 看板
- 小米运动健康 CSV 导入、Excel 导出与滚动备份

## 适用场景

- 每天像聊天一样发一句话或饭菜照片记录饮食热量
- 在 Obsidian 里查看健康总览与每日流水归档
- 从小米运动健康导入穿戴设备数据统一管理
- 浏览器打开本地看板查看体重趋势与营养达标率

## 场景标签

 · 领域:健康/个人数据管理

## 证据(README 行号)

> L23: - **对话即记录（AI-Native）**：内置 `AGENTS.md` 协作规范，搭配 Antigravity / Claude Code / Cursor / Codex 等 AI 助手使用时，发一句“午餐吃了煎鸡胸肉 20
> L28: - **零外部依赖、100% 本地私密**：核心 CLI（近 2000 行 `scripts/health_db.py`）仅依赖 Python 标准库，所有体重、照片与记录全部保存在本地硬盘。

## 星数曲线

```mermaid
xychart-beta
    title "wangjinbing174-del/ai-health-os 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 5 --> 9
    line [6, 8, 8]
```

2026-12-17 6 → 2026-12-21 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c086a3186016` · [字段定义](../../DATASET.md)*
