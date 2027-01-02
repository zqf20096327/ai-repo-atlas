# gonnafaraway/pi-go

⭐ 4 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/gonnafaraway/pi-go) · 个人维护

**Go 编写的终端编码 Agent 与可嵌入的 Go SDK**

Pi 的 Go 移植：读取代码、编辑文件并运行测试，可在终端聊天、以 Windows 桌面聊天窗口运行，或作为 Go SDK 嵌入应用并通过 RPC 调用。提供 Windows/Linux/macOS 二进制下载，用 /login 连接服务商，或以 --provider ollama 指定本地模型。默认允许编辑文件与运行 shell 命令，README 附 30 任务基准测试结果与内存/耗时数据，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端聊天、Windows 桌面聊天、Go SDK/RPC 嵌入三种使用形式
- Agent 默认具备编辑文件与运行 shell 命令的工具能力
- 支持通过 --provider ollama 使用本地运行模型
- 提供基准测试数据与复现脚本入口

## 适用场景

- 在终端向 Agent 提问代码位置并让它改文件跑测试
- 用管道把 git diff 交给 Agent 做补丁审查
- 在 Go 应用中通过 SDK 嵌入只读会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **pi-go** is a Go port of Pi. It reads your code, edits files and runs tests. Use it in the terminal, open a Windows
> L9: Download the binary for Windows, Linux or macOS. Extract it, put `pi` on your `PATH` and run `pi` in a trusted proje

## 星数曲线

```mermaid
xychart-beta
    title "gonnafaraway/pi-go 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e57d4e8b3e78` · [字段定义](../../DATASET.md)*
