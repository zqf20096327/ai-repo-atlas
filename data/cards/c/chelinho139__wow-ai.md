# chelinho139/wow-ai

⭐ 205 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/chelinho139/wow-ai) · 个人维护

**让玩家在魔兽世界内与本地编码 Agent 对话的插件+桥接器**

由魔兽世界插件与本地桥接程序组成的工具：游戏内提供聊天窗口，向本机已安装的编码 Agent CLI（Claude Code、Codex、Grok Build、Antigravity、Hermes）发送任务并接收回复。因插件沙箱无网络，桥接器通过屏幕捕获画面角落的颜色方块编码读出消息，并以预生成槽位插件文件写回回复；支持多会话并行、任务进度显示、地图标记绘制、宏生成，提供 Windows/Linux(Wine)/macOS 安装路径。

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

- 屏幕颜色方块编码 + 槽位插件文件的双向通道，绕过插件沙箱网络限制
- 同一窗口可切换多个 Agent CLI，会话按聊天独立持久
- Agent 可在世界地图绘制路线标记，附带导航箭头
- 安装脚本自动定位游戏客户端并生成约 15,000 个槽位文件

## 适用场景

- 在游戏内等待任务间隙查看编码任务的回复
- 让 Agent 结合角色/任务上下文生成游戏宏
- 让 Agent 在地图上标注采集点与任务路线

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Chat with your local coding agents from inside **World of Warcraft: Forever**: Claude Code, OpenAI Codex, xAI's Grok
> L28: WoW addons are sandboxed: no network, no file reads at runtime. Two doors remain. **Out:** the addon draws your mes
> L33: ## Agents

## 星数曲线

```mermaid
xychart-beta
    title "chelinho139/wow-ai 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 194 --> 206
    line [195, 196, 197, 198, 200, 201, 202, 203, 204, 205, 205]
```

2026-11-26 195 → 2026-12-25 205（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `380c491820d4` · [字段定义](../../DATASET.md)*
