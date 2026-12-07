# chelinho139/wow-ai

⭐ 197 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/chelinho139/wow-ai) · 个人维护

**在魔兽世界中与 Claude Code 等编码代理对话的插件+桥接工具**

由 WoW 插件与外部桥接程序组成的工具：玩家在游戏内聊天窗口向本机已安装的编码代理 CLI（Claude Code、Codex、Grok Build、Antigravity、Hermes）发送任务，代理在后台无头运行，回复回显到游戏聊天。机制上利用插件沙箱留下的两条通道：插件在屏幕角落绘制 4 像素色块供桥接截屏解码（出），桥接写入 200 个预生成槽位插件由游戏按定时器加载（入）。要求窗口化/无边框模式，代理需已安装并登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕色块编码+截屏解码与槽位插件池的双向通信机制
- 每个聊天独立代理会话，多代理并行并各自绑定工作目录
- 代理可读取角色/等级/天赋/任务日志，并在世界地图绘制路线与采集点
- Windows、Linux(Wine/X11)、macOS 原生客户端三平台运行说明

## 适用场景

- 打副本/做任务时后台跑编码代理任务，完成后游戏内收到提醒
- 在游戏里让代理生成宏并一键放到动作条
- 让代理根据采集技能在地图上标注草药/矿石刷新点

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Chat with your local coding agents from inside **World of Warcraft: Forever**: Claude Code, OpenAI Codex, xAI's Grok
> L22: WoW addons are sandboxed: no network, no file reads at runtime. Two doors remain. **Out:** the addon draws your mes

## 星数曲线

```mermaid
xychart-beta
    title "chelinho139/wow-ai 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-07"]
    y-axis "stars" 144 --> 201
    line [148, 170, 178, 180, 182, 184, 186, 188, 189, 191, 192, 193, 195, 196, 197, 197]
```

2026-11-07 148 → 2026-12-07 197（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `0a3e6e28f27e` · [字段定义](../../DATASET.md)*
