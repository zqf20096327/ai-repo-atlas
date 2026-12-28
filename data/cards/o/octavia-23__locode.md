# octavia-23/locode

⭐ 21 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/octavia-23/locode) · 个人维护

**本地运行的低显存 AI 编码代理：Windows 桌面应用与 CLI**

面向消费级硬件（README 称含 6 GB VRAM 笔记本）的本地优先编码代理，以内置 Vulkan 版 llama.cpp 运行开源权重 GGUF 模型，提供 Windows x64 安装包与终端 CLI 两种形态。机制上包括：8 个模型的目录与多量化选择、GPU/RAM 卸载与 KV 缓存调优、多策略文件编辑、编辑前审批门与快照回滚（/undo）、与 tsc/pytest/cargo check 等的自动验证集成、硬件监控遥测，以及路径限制、密钥脱敏等安全设计。可选接入云端 API。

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

- 内置 llama.cpp 运行时（无需 Ollama），支持 CUDA 构建或任意 OpenAI 兼容服务器替换
- 8 模型 GGUF 目录，带 VRAM 适配标签与分片下载、SHA-256 校验
- 审批门 + 编辑前快照回滚，集成 tsc/npm test/pytest/cargo check 自动验证
- mmproj 视觉投影支持与自适应思考等级（读取 llama-server /props）

## 适用场景

- 在低显存笔记本上本地运行开源模型写代码、修 bug
- 不希望代码发送到云端时的本地编码助手
- 对文件修改需要审批与回滚的代理工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Locode is a local-first AI coding agent designed for running open-weight models — from compact 1B models to larger M
> L68: Locode runs local-first with the bundled **llama.cpp** runtime (`.gguf` models with custom binary/flags, `mmproj` v
> L35: - **Zero-setup local desktop app (Windows x64):** Download `Locode_0.5.0_x64-setup.exe` — ships with Node and a pin

## 星数曲线

```mermaid
xychart-beta
    title "octavia-23/locode 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 14 --> 22
    line [15, 17, 19, 20, 21]
```

2026-12-24 15 → 2026-12-28 21（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `281149c2b363` · [字段定义](../../DATASET.md)*
