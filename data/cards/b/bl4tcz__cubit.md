# bl4tcz/cubit

⭐ 4 · Go · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/bl4tcz/cubit) · [官网](https://github.com/bl4tcz/cubit/blob/main/docs/GUIDE.md) · 个人维护

**给 Minecraft 玩家提供开箱即用的自动化机器人，网页面板控制**

用 Go 编写的成品 Minecraft Java 机器人：支持挖矿、伐木、挖掘、AFK 挂机、PvP 战斗与护卫/区域防御，通过浏览器网页面板、游戏内聊天命令、Discord 或 HTTP API 控制。移动采用 A* 寻路，掉线后自动重连并恢复任务。可选接入本地 Ollama 模型把自然语言转为命令，数据不出本机。单个约 20 MB 静态二进制即可运行，无需 Java 等运行时，每机器人约占 70 MB 内存。README 提醒多数公共服务器禁止机器人，建议用于自有或允许机器人的服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 挖矿/伐木/挖掘/AFK/PvP 等成品命令，无需编程
- A* 加权寻路，支持跳跃、落水、搭塔架桥
- 可选本地 Ollama 模型解析自然语言指令（/ask）
- 单二进制覆盖 Linux/macOS/Windows/树莓派/Android(Termux)

## 适用场景

- 在自己的 Minecraft 服务器上让机器人 24/7 挂机或自动挖矿
- 给玩家当护卫或守卫区域
- 用 Discord 斜杠命令远程查看和操控机器人
- 通过 HTTP API 脚本化批量管理机器人

## 场景标签

 · 领域:游戏/自动化工具

## 证据(README 行号)

> L23: Most Minecraft bot projects are libraries: you write the bot yourself. **Cubit is the finished bot.** Install it, o
> L47: - **Plain-language orders** through a free **local AI (Ollama)**: "mine 20 iron and bring it to me". It's optional,

## 星数曲线

```mermaid
xychart-beta
    title "bl4tcz/cubit 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-29 4 → 2026-12-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `234be4180d5e` · [字段定义](../../DATASET.md)*
