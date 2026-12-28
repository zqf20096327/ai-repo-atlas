# decompteam/decompdecomp

⭐ 301 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/decompteam/decompdecomp) · [官网](https://decomp.ndelic.com/) · 组织维护

**AI agent 反编译自有游戏为字节级等价 C/C++ 的桌面应用**

面向游戏逆向社区与开发者的桌面应用：用户导入自己拥有的游戏（ROM/光盘镜像/EXE），AI helper agent 编写 C/C++，由原版编译器构建并逐字节比对，匹配成功后导出可重新构建原游戏的 decomp 工程。autopilot 免费匹配简单函数，Deep permuter 用本地重写无 token 地攻克难题；支持多 agent 并行、MCP 接入外部 AI 工具、提示词与工具自定义。要求用户只使用自己拥有的游戏，不包含游戏代码，部分平台与加密格式不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI agent 写 C/C++，以字节级匹配为判定标准
- autopilot 免费匹配简单函数，Deep permuter 本地重写不用 AI token
- 支持 N64/PS1/PS2/PS3/PS4/GameCube/Wii/PC 等多平台游戏
- 支持 Claude Code、Codex、Cursor 等多种 CLI agent 及任意 API 模型，可经 MCP 接入其他工具

## 适用场景

- 把自有的 N64/PS1 等老游戏反编译为可重建的 C/C++ 工程
- 并行运行多个 AI helper 分工匹配不同函数
- 参与社区 decomp 项目时贡献匹配代码

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: decompdecomp is an app that decompiles games you own. Helper agents write C or C++, the game's original compiler bu
> L92: 2. **Start helper agents.** Click **Start agents**. Choose any API model (Anthropic, DeepSeek, OpenRouter, OpenAI, 

## 星数曲线

```mermaid
xychart-beta
    title "decompteam/decompdecomp 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 293 --> 302
    line [294, 296, 297, 298, 300, 301]
```

2026-12-23 294 → 2026-12-28 301（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `77fbe1b35ec7` · [字段定义](../../DATASET.md)*
