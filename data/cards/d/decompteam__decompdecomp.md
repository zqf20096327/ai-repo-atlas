# decompteam/decompdecomp

⭐ 306 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/decompteam/decompdecomp) · [官网](https://decompdecomp.xyz) · 组织维护

**AI agent 将你拥有的游戏反编译为可逐字节重建的 C/C++**

桌面应用：打开用户自有的游戏 ROM/镜像/可执行文件，autopilot 先免费匹配简单函数，helper agent 编写 C/C++，用原版编译器编译并与原游戏逐字节比对，匹配成功即计入；最终导出可重新构建游戏的 decomp 工程。支持 N64/PS1/PS2/GameCube/Wii/DS/GBA/Windows PC 等多平台，helper 可选多种 CLI agent（Claude Code、Codex 等）或任意 API/本地模型，另有 Deep permuter 本地无 token 改写与 MCP 接入。PS1/PS2/多数 N64 在 Windows 上需 WSL 2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 函数匹配以逐字节一致为判定标准，导出工程可重新构建游戏
- 支持多种 CLI helper agent 与任意 API/本地模型，可多 agent 并行处理不同函数
- autopilot 免费匹配简单函数，Deep permuter 本地改写不消耗 AI token
- 支持 MCP 连接外部 AI 工具，并可编辑 agent 提示词模板与工具开关

## 适用场景

- 把自己拥有的老游戏反编译成可重建的 C/C++ 工程
- 用多个 AI agent 并行攻克不同函数的匹配
- 接入自己的 Claude Code/MCP 工具参与反编译任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: decompdecomp is an app that decompiles games you own. Helper agents write C or C++, the game's original compiler bu
> L92: 2. **Start helper agents.** Click **Start agents**. Choose any API model (Anthropic, DeepSeek, OpenRouter, OpenAI, 
> L94: 3. **Watch the map.** Each square is a function and turns green when it matches. The autopilot matches the easy fun

## 星数曲线

```mermaid
xychart-beta
    title "decompteam/decompdecomp 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 293 --> 307
    line [294, 296, 297, 298, 300, 301, 304, 306, 306]
```

2026-12-23 294 → 2027-01-02 306（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2ea22aacde49` · [字段定义](../../DATASET.md)*
