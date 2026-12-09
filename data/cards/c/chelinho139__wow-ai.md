# chelinho139/wow-ai

⭐ 198 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/chelinho139/wow-ai) · 个人维护

**在魔兽世界游戏内对话本地编码代理的工具**

由 WoW 插件与外部桥接进程组成：插件在屏幕角落用彩色方块编码消息，桥接进程每秒四次截屏解码后，以无头模式在指定文件夹运行 Claude Code、Codex、Grok Build、Antigravity 或 Hermes CLI，回复通过预生成的 200 个槽位插件写回游戏。支持多并行会话、角色上下文注入、地图标注绘制、宏生成，插件仅使用文档化 addon API，不注入代码或读取游戏内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过屏幕角落色块编码与槽位插件文件实现游戏与代理的双向通信
- 支持 5 种代理 CLI，每个会话可绑定不同代理与工作目录
- 代理可读取角色等级、天赋、任务日志并 shift-click 传入物品/任务
- 代理可在世界地图绘制编号路线、采集点，并提供跟随导航箭头

## 适用场景

- 打副本间隙给编码代理派任务，回城收取结果
- 在游戏内让代理根据当前任务生成宏并拖入动作条
- 让代理在地图上标出任务路线与矿点并逐步导航

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Chat with your local coding agents from inside **World of Warcraft: Forever**: Claude Code, OpenAI Codex, xAI's Grok
> L28: WoW addons are sandboxed: no network, no file reads at runtime. Two doors remain. **Out:** the addon draws your mes
> L35: The bridge drives whichever of these you have installed; each chat can use a different one.

## 星数曲线

```mermaid
xychart-beta
    title "chelinho139/wow-ai 星数(近 14 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-09"]
    y-axis "stars" 176 --> 200
    line [178, 180, 182, 184, 186, 188, 189, 191, 192, 193, 195, 196, 197, 198]
```

2026-11-10 178 → 2026-12-09 198（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6ff3a1cec4b1` · [字段定义](../../DATASET.md)*
