# pytraveler/LlamaServerLauncherAvalonia

⭐ 89 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/pytraveler/LlamaServerLauncherAvalonia) · 个人维护

**跨平台桌面工具：图形化管理 llama.cpp llama-server 实例**

基于 Avalonia UI 与 .NET 10 的桌面应用，用于启动和管理 llama.cpp llama-server 实例：提供启动配置（模型路径、HuggingFace 下载、网络/API Key）、模型与生成参数的图形化设置、基于 GGUF 元数据的显存占用估算与可行性提示、多实例并行管理与实时推理统计、基准测试运行与对比，以及为模型附加 MCP 服务器调用外部工具。通过解析 `llama-server --help` 自动检测当前构建支持的参数，内置帮助可离线使用。支持 Windows、Linux、macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图形化配置并启动多个 llama-server 实例，支持启动/停止/自动重启/托盘控制
- 读取 GGUF 元数据与张量表，给出 VRAM 占用分解与启动前适配判定
- 从 HuggingFace 搜索并下载 .gguf 模型，支持断点续传与门控仓库 token
- 基准测试记录 /metrics 与每秒 token 数，支持多运行对比并导出 Markdown

## 适用场景

- 本地管理多个 llama-server 实例及其启动配置
- 下载模型前估算显存占用，判断能否在当前显卡上运行
- 对不同参数配置做基准测试并对比性能
- 为本地模型配置 MCP 服务器以调用外部工具

## 场景标签

 · 领域:LLM 基础设施/本地推理管理

## 证据(README 行号)

> L14: A cross-platform desktop application for launching and managing llama.cpp server instances with an intuitive graphi
> L16: Built with Avalonia UI and .NET 10.
> L111: ### Multi-Instance Server Management

## 星数曲线

```mermaid
xychart-beta
    title "pytraveler/LlamaServerLauncherAvalonia 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-22", "2026-12-24"]
    y-axis "stars" 82 --> 90
    line [83, 85, 86, 88, 89, 89]
```

2026-11-25 83 → 2026-12-24 89（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `688e9f4986fb` · [字段定义](../../DATASET.md)*
