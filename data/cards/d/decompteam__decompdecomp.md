# decompteam/decompdecomp

⭐ 301 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/decompteam/decompdecomp) · [官网](https://decomp.ndelic.com/) · 组织维护

**AI agent 将你拥有的游戏反编译为可逐字节重建的 C/C++**

一款桌面应用：导入你拥有的游戏 ROM/光盘镜像/可执行文件，由 helper agent 编写 C/C++，用游戏原编译器构建，仅当结果与原游戏逐字节一致时判定函数匹配；autopilot 先免费匹配简单函数，导出时生成可重新构建游戏的反编译工程。支持 N64/PS1/PS2/GameCube/Wii/DS/GBA/Windows PC 等 13 个平台，agent 可接 API 模型或多种 CLI 工具，支持 MCP 接入外部 AI 工具，一切在本地运行。部分平台需 WSL 2 或专用编译器，尚无整游戏完成反编译。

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

- 逐字节匹配判定：只有与原游戏 byte-identical 的函数才算通过
- autopilot 免费匹配简单函数，Deep permuter 无 AI token 做本地重写
- 可接任意 API 模型或 Claude Code/Codex/Cursor 等 CLI agent，多 agent 并行
- 支持 MCP 将其他 AI 工具接入项目

## 适用场景

- 把自己拥有的 N64/PS 游戏反编译成可重建的 C/C++ 工程
- 用多个 agent 并行攻坚游戏内不同函数的匹配
- 在无桌面服务器上通过 SSH 隧道在浏览器中运行完整 GUI

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: decompdecomp is an app that decompiles games you own. Helper agents write C or C++, the game's original compiler bu
> L92: 2. **Start helper agents.** Click **Start agents**. Choose any API model (Anthropic, DeepSeek, OpenRouter, OpenAI, 
> L97: 4. **Export.** Use **Export** in the project header. You get a decomp project that builds your game again, byte for

## 星数曲线

```mermaid
xychart-beta
    title "decompteam/decompdecomp 星数(近 7 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 293 --> 302
    line [294, 296, 297, 298, 300, 301, 301]
```

2026-12-23 294 → 2026-12-29 301（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `99101da5af27` · [字段定义](../../DATASET.md)*
