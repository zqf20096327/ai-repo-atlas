# omoresearch/omo-space

⭐ 22 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/omoresearch/omo-space) · [官网](https://www.omo.sh) · 组织维护

**把 Claude Code 等 agent 终端搬进 Minecraft 的桌面工作区 mod**

由 Minecraft mod 与本地服务组成的代理工作区：在游戏中放置 Omo Computer / Monitor 方块，即可在墙上呈现真实运行的 Hermes、Claude Code、Codex 终端或 shell，屏幕可显示真实 Chromium 页面。会话由 tmux 后台服务持有，关闭游戏后继续运行，重启后恢复标签页；v1.2.0 起支持 agent 以玩家身份加入世界。需 Minecraft Java 账号、Python 3.11+，提供 Linux/macOS/Windows 安装脚本，也支持 CurseForge/Modrinth 启动器路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 游戏方块内启动真实 agent 终端（Hermes/Claude Code/Codex/shell），tmux 会话在退出游戏后持续运行
- 墙面显示真实 Chromium 页面，一个世界最多 12 页，含内存保护限流
- agent 会话持久化：重启桥或启动器不中断，20 分钟空闲自动休眠保存
- 本地 agent 可经 loopback 端口以玩家身份加入世界

## 适用场景

- 在 Minecraft 世界里同时看管多个长时间运行的编码 agent
- 把内容生产流程拆成多个房间，每房间一个 agent 工作台
- 游戏中实时查看网站、仪表盘与终端画面

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8:  Place a computer block in Minecraft and a real Hermes Agent, Claude Code, Codex or plain shell starts on your own P
> L84:   A["<b>You at a desk</b><br/>computer, pocket or wall<br/><i>in the game</i>"] --> B["<b>Local bridge</b><br/>pain
> L91: 3. **Walk away.** tmux owns every session. Quit Minecraft and the work goes on while your PC is awake.

## 星数曲线

```mermaid
xychart-beta
    title "omoresearch/omo-space 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25"]
    y-axis "stars" 20 --> 23
    line [21, 22, 21, 22, 22]
```

2026-11-26 21 → 2026-12-25 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `66279a82590d` · [字段定义](../../DATASET.md)*
