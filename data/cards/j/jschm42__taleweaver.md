# jschm42/taleweaver

⭐ 31 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jschm42/taleweaver) · 个人维护

**本地运行的 AI 文字冒险游戏引擎，游戏规则约束 AI 叙事**

开源文字冒险引擎：把世界状态保存在游戏引擎中，玩家自由输入后先由引擎校验锁、物品栏、骰子与脚本，再由 AI 生成描述。支持角色语音、图像与音乐生成（云服务或本地模型），面向玩家提供任务/战斗/存档系统，面向作者提供 World-Builder、可视化编辑器、Python 脚本与验证工具。通过 API key 或本地模型接入，数据保留在本地机器。另内置实验性卡牌骰子玩法 TaleClash，并提供 MCP 服务器供编码 agent 构建冒险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引擎先校验游戏规则，AI 仅负责描述结果
- 支持云 API 或本地 Ollama/OpenAI 兼容服务作为模型来源
- World-Builder 可从故事构想生成可玩冒险，含验证与修复建议
- 内置 MCP 服务器与 agent skills，支持 Claude Code/Cursor 等编码 agent 构建冒险

## 适用场景

- 在本地机器上玩带插画和配音的 AI 文字冒险
- 用 World-Builder 和可视化编辑器创作自己的冒险
- 用编码 agent 通过 MCP 接口批量生成与验证冒险内容

## 场景标签

`编码 Agent` `语音合成` · 领域:编码与开发

## 证据(README 行号)

> L26: TaleWeaver keeps the world in a game engine. You type whatever you like, the engine checks locks, inventory, dice a
> L47: Open `http://127.0.0.1:8000`, add your AI provider under **Administration → API keys** and start an adventure from 

## 星数曲线

```mermaid
xychart-beta
    title "jschm42/taleweaver 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2027-01-02"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-12-04 29 → 2027-01-02 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7ecc6ac56fe1` · [字段定义](../../DATASET.md)*
