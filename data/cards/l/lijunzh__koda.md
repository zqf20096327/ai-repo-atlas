# lijunzh/koda

⭐ 17 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lijunzh/koda) · [官网](https://lijunzh.github.io/koda/) · 个人维护

**开发者的 Rust 终端 AI 编码代理，读取/编辑项目并执行命令**

面向 macOS 与 Linux 的 AI 编码代理：读取并编辑项目文件，在内核沙箱中运行命令，支持终端 TUI、桌面应用（Apple Silicon）与脚本三种使用方式。提供 Auto/Plan 两种模式，破坏性命令由第二模型复核或询问用户。模型可选 15 个 provider，含本地服务器；`koda --oss` 无 API key 启动本地模型。线程、设置与密钥存于本地，无遥测。MIT 许可，经 Homebrew 或 Cargo 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核沙箱包裹每条命令（macOS Seatbelt / Linux bubblewrap）
- 支持 15 个模型 provider，含本地服务器
- koda --oss 无 API key 启动 llama.cpp 本地模型
- 客户端 API 与 JSON-RPC 协议支持嵌入

## 适用场景

- 让代理自动修复失败的测试并执行命令
- 在脚本或 CI 中用 koda exec 非交互运行提示
- 无 API key 场景下用本地模型进行编码辅助

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Koda is an AI coding agent for macOS and Linux.** It reads and edits your
> L22: - **Your choice of model:** [15
> L79: |koda-oss|`koda --oss`: a local model on llama.cpp|

## 星数曲线

```mermaid
xychart-beta
    title "lijunzh/koda 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-28"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-25 17 → 2026-12-28 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cb39633010cd` · [字段定义](../../DATASET.md)*
