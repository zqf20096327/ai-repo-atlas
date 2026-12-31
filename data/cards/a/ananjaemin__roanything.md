# ananjaemin/roanything

⭐ 3 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/ananjaemin/roanything) · 个人维护

**让编码代理构建并实测 Roblox 游戏的开源工具包**

以 npm 全局命令安装的 Node.js 工具包，为编码代理（Claude Code、Codex 等）提供 Roblox 游戏开发技能：init 生成含示例游戏与代理说明的项目，游戏规则用不含 Roblox 服务的纯 Luau 编写，使测试与机器人复用玩家同款代码。核心是四步验证链：check（格式/类型/构建）、sim（机器人批量对局）、play（经 Roblox Studio 内置 MCP 服务器实机试玩）、report（HTML 报告与截图），每步不过即失败。需 Node.js 22+ 与 Roblox Studio，仅 Tested on Windows 11，macOS 的 play 未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- check/sim/play/report 四步验证链，report 在结果过期或未通过时失败
- sim 用机器人秒级跑数百局并按胜率阈值判定难度
- play 经 Roblox Studio 内置 MCP 服务器模拟点击、双人与手机触控试玩
- 37 个植入 bug 的自测试集，CI 上 check/sim 需全部捕获

## 适用场景

- 用一句话让编码代理从零搭一个可玩的 Roblox 游戏
- 让机器人自动测试游戏数值是否过易或过难
- 生成带截图的 HTML 报告证明游戏各步骤通过
- 研究同类 Roblox 游戏与热门趋势（research 命令）

## 场景标签

 · 领域:游戏开发/AI 工具链

## 证据(README 行号)

> L5:  Free, open-source toolkit that lets your coding agent build a Roblox game and prove that it works .
> L51: Open `my-game` in Claude Code, Codex or another agent that can run commands, and say what game you want. The projec

## 星数曲线

```mermaid
xychart-beta
    title "ananjaemin/roanything 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6e5cb96f43ac` · [字段定义](../../DATASET.md)*
