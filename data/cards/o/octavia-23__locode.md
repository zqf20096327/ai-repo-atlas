# octavia-23/locode

⭐ 26 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/octavia-23/locode) · 个人维护

**低显存 Windows 本地 AI 编码 Agent，桌面与 CLI 双形态**

以 Rust 为核心的本地 AI 编码 Agent，Windows 桌面应用（Tauri + 内置 Vulkan llama.cpp）与独立终端 CLI 共享同一内核，无需 Node.js 运行时。内置 8 个 GGUF 模型目录与多量化选择下载，支持 mmproj 视觉、可调思考档位与上下文/KV 缓存配置；带文件树、可编辑代码视图与 diff 逐块接受、Git 面板、多 Shell 终端等完整工作区。编辑前需确认（approval gate）、提供 /undo 回滚，并集成 tsc、npm test、pytest、cargo check 做自动验证。面向使用消费级硬件（含 6 GB VRAM 笔记本）本地运行开放权重模型的开发者，另可通过 API key 接入云服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Vulkan llama.cpp 运行时与 8 个 GGUF 模型目录，带硬件适配标签（Fits VRAM/Tight VRAM 等）
- 桌面工作区含文件树、可编辑代码视图、逐 hunk 接受/拒绝的 diff、Git 面板与多 Shell 终端
- 编辑与危险命令需确认（approval gates），支持 /undo 快照回滚，并集成 tsc/npm test/pytest/cargo check 自动验证
- 可更换推理引擎（CUDA 构建、Strata 或任意 OpenAI 兼容服务器），支持 mmproj 视觉与逐请求思考档位切换

## 适用场景

- 在 6 GB 显存的笔记本上本地运行 MoE 模型做编码任务
- 让 Agent 定位并修复失败的测试，编辑文件后自动重跑验证
- 通过 CLI 非交互模式自动执行修复任务（--auto）
- 扫描本地已有的 GGUF 模型文件夹（含 LM Studio、Hugging Face 缓存）复用模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Locode is a local-first AI coding agent built around a **native Rust core** (`locode-core`) shared by a **Windows de
> L97: Locode runs local-first with the bundled **llama.cpp** runtime (`.gguf` models with custom binary/flags, `mmproj` v

## 星数曲线

```mermaid
xychart-beta
    title "octavia-23/locode 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 27
    line [15, 17, 19, 20, 21, 26, 26]
```

2026-12-24 15 → 2027-01-02 26（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `8cd04c8119be` · [字段定义](../../DATASET.md)*
