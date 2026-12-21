# n-delic/decompdecomp

⭐ 295 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/n-delic/decompdecomp) · [官网](http://decomp.ndelic.com/) · 组织维护

**AI agent 辅助反编译自有游戏为可逐字节重建的 C/C++ 的桌面应用**

桌面应用：打开用户自有的 ROM/光盘镜像/程序文件，由 helper agent（CLI agent 或任意 API 模型）编写 C/C++，用游戏原版编译器编译，仅当结果与原游戏逐字节一致时才匹配函数；autopilot 先免费匹配简单函数，Deep permuter 用本地重写不消耗 token。导出后得到能重新构建出原游戏的 decomp 工程。支持 N64/PS/PS2/GC/Wii/DS/GBA/Windows PC 等多平台，Linux/Windows/macOS 三端提供安装包，无桌面机器可经 SSH 隧道以浏览器 GUI 运行。不含游戏文件与 Sony SDK。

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

- 以逐字节一致（byte-identical）作为函数匹配判据
- 支持 Claude Code/Codex/Cursor/Kimi/opencode 等 CLI agent 与 Anthropic/DeepSeek/OpenAI/OpenRouter/本地模型等 API 模型并行工作
- autopilot 免费匹配简单函数，Deep permuter 本地重写不用 token
- 通过 MCP 与其他 AI 工具建立连接，可编辑 agent 的提示词模板与工具开关

## 适用场景

- 把自有的 N64/PS1/PS2 等老游戏反编译为可重建的 C/C++ 工程
- 同时启动多个 agent 并行匹配不同函数
- 从 decomp.wtf 迁移旧的反编译项目继续工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: decompdecomp is an app that decompiles games you own. Helper agents write C or C++, the game's original compiler bu
> L92: 2. **Start helper agents.** Click **Start agents**. Choose any API model (Anthropic, DeepSeek, OpenRouter, OpenAI, 

## 星数曲线

```mermaid
xychart-beta
    title "n-delic/decompdecomp 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 283 --> 296
    line [284, 285, 287, 288, 290, 291, 292, 290, 293, 295, 295]
```

2026-12-05 284 → 2026-12-21 295（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1932b348e1c7` · [字段定义](../../DATASET.md)*
