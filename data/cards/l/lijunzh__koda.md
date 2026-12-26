# lijunzh/koda

⭐ 17 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/lijunzh/koda) · [官网](https://lijunzh.github.io/koda/) · 个人维护

**Rust 编写的终端 AI 编码代理：读写项目并沙箱执行命令**

面向 macOS 与 Linux 的 AI 编码代理，用 Rust 实现：读取并编辑项目文件，在内核级沙箱（macOS 用 Seatbelt、Linux 用 bubblewrap）内运行 shell 命令。提供全屏 TUI 与无界面 `koda exec` 两种运行方式，支持脚本与 CI 调用。默认 Auto 模式自动执行、破坏性命令前询问；另有 Plan 模式只读并给出方案。模型可从 15 个 provider 中选择，`koda --oss` 可在本地 llama.cpp 上启动模型且无需 API key；会话、设置与密钥存储在本机，声明无遥测。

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
- 支持 15 个模型 provider，含本地服务器；`--oss` 免 API key 本地运行
- TUI 与 `koda exec` 两种模式，后者可用于脚本和 CI
- 拆分为多个已发布 crate，提供 JSON-RPC 2.0 客户端协议用于嵌入

## 适用场景

- 在终端里让代理读取代码库、修改文件并运行测试排查失败用例
- 在 CI 或脚本中通过 `koda exec` 以单条提示执行任务
- 无 API key 场景下用本地模型进行编码辅助
- 需要命令在沙箱内受控执行的工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Koda is an AI coding agent for macOS and Linux.** It reads and edits your
> L22: - **Your choice of model:** [15
> L77: |koda-core|The engine: the agent loop, tools, approval and compaction|

## 星数曲线

```mermaid
xychart-beta
    title "lijunzh/koda 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-25 17 → 2026-12-26 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `378cb9877e5c` · [字段定义](../../DATASET.md)*
