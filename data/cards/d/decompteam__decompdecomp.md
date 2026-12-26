# decompteam/decompdecomp

⭐ 298 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/decompteam/decompdecomp) · [官网](https://decomp.ndelic.com/) · 组织维护

**AI agent 把你拥有的游戏反编译为可字节级重建的 C/C++**

桌面应用：针对用户自有的游戏 ROM/镜像/可执行文件，由 helper agent 编写 C/C++，用游戏当年的原版编译器编译，只有与原文件字节一致才算匹配；autopilot 先免费匹配简单函数，困难函数可走不耗 AI token 的 Deep permuter。导出产物是能重新构建游戏本体的 decomp 项目。支持 N64/PS1/PS2/GC/Wii 等多平台，通过安装包或源码安装，本地运行、不外发游戏文件。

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

- agent 写 C/C++、原版编译器构建、按字节一致判定匹配
- autopilot 先免费匹配简单函数；Deep permuter 本地重写不耗 AI token
- 支持 N64/PS 系/PS2/PS3/PS4/GC/Wii/Xbox/PC 等多平台起始格式
- 支持 MCP 连接外部 AI 工具，并可在无桌面服务器上以 decomp serve 运行

## 适用场景

- 把自有游戏反编译为可重建的 C/C++ decomp 项目
- 多台 agent 并行为不同函数编写匹配代码
- 为社区 decomp 项目补匹配困难函数

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: decompdecomp is an app that decompiles games you own. Helper agents write C or C++, the game's original compiler bu
> L92: 2. **Start helper agents.** Click **Start agents**. Choose any API model (Anthropic, DeepSeek, OpenRouter, OpenAI, 
> L94: 3. **Watch the map.** Each square is a function and turns green when it matches. The autopilot matches the easy fun

## 星数曲线

```mermaid
xychart-beta
    title "decompteam/decompdecomp 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 293 --> 299
    line [294, 296, 297, 298]
```

2026-12-23 294 → 2026-12-26 298（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `87c57a18c99c` · [字段定义](../../DATASET.md)*
