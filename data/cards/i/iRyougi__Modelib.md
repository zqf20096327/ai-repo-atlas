# iRyougi/Modelib

⭐ 3 · C# · MIT · 推送 2026-12-02 · [GitHub](https://github.com/iRyougi/Modelib) · 个人维护 · 中文 README

**把 AI 模型接入《杀戮尖塔2》真实客户端的接口模组**

Modelib 是《杀戮尖塔2》的接口模组，运行在游戏进程内，通过带版本号的本机 TCP 协议（modelib/1）将每个决策点交给外部程序，并在真实界面执行模型的选择。观测可插拔：可见局面 JSON 快照、AlphaDefect 观测格式 19–29 或自写适配器。玩家经 Steam 创意工坊订阅即可按 F8 托管对局、F9 切换模型，无需装 Python 或编译；开发者可用 dotnet 编译、C# API ModelibApi 或 Python 客户端接入。仅支持单人标准模式，依赖正版游戏 v0.114.0、.NET 9.0 SDK 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 版本化回环 TCP 协议 modelib/1 交付决策，真实 UI 执行
- 可插拔观测：visible_state/1 JSON 快照、AlphaDefect 格式 19–29、自写适配器插件
- F8 托管/收回、F9 选模型面板，支持整局或仅战斗托管
- 面向下游 mod 的 C# 接口 ModelibApi 0.4.0 与模型打包 CLI

## 适用场景

- 创意工坊订阅模型包，让 AI 接管对局或给出建议
- 将自制模型打包为 .onnx + agent.py 发布到工坊
- 通过 C# API 为 Modelib 编写面板、设置界面等独立 mod
- 在隔离模式下批量测试模型并与 headless 参照引擎对拍

## 场景标签

 · 领域:游戏/AI 接口

## 证据(README 行号)

> L3: **Modelib** is a mod for *Slay the Spire 2* that connects AI models to the real game client. It runs inside the game
> L44: - **正式客户端模式**：装进你自己的游戏（例如从创意工坊订阅，或者把 `Modelib.dll` 和 `Modelib.json` 放进游戏目录的 `mods/Modelib/`），从 Steam 正常启动。Modelib 自
> L110: |`runtimes/onnx/`|通用轻量共享运行环境 `Modelib.Runtime.Onnx`（Python + NumPy + ONNX Runtime）构建脚本与入口|

## 星数曲线

```mermaid
xychart-beta
    title "iRyougi/Modelib 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `1c62c59e28be` · [字段定义](../../DATASET.md)*
