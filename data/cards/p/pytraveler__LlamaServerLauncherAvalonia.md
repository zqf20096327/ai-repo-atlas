# pytraveler/LlamaServerLauncherAvalonia

⭐ 86 · C# · MIT · 推送 2026-11-05 · [GitHub](https://github.com/pytraveler/LlamaServerLauncherAvalonia) · 个人维护

**给本地 LLM 用户的 llama.cpp 服务器桌面启动与管理工具**

基于 Avalonia UI 与 .NET 8 的跨平台桌面应用，用于启动和管理多个 llama.cpp llama-server 实例。功能包括：启动配置档案、从应用内下载 llama.cpp 构建与 HuggingFace 模型（支持 .part 断点续传）、读取 GGUF 元数据与张量表估算 VRAM 占用并在启动前给出判定、多实例管理（健康轮询、每秒 token 统计、崩溃自动重启、系统托盘）、基准测试运行与保存对比、为模型配置 MCP 服务器以在 llama.cpp WebUI 中调用外部工具。Windows、Linux、macOS 可用。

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

- 读取 GGUF 元数据与张量表，启动前估算模型是否装入当前可用 VRAM
- HuggingFace 下载器支持搜索、量化列表、断点续传与 gated 仓库 token
- 多实例管理：/health 轮询、推理速率统计、崩溃重启、进程树清理
- 基准测试记录 /metrics 与 token 速率，支持 Markdown 报告对比与导出

## 适用场景

- 本地运行多个 llama-server 实例并逐一切换配置档案
- 下载模型前判断自己的显卡能否装下该量化版本
- 对不同的启动参数做基准测试并保存对比报告
- 给本地模型挂 MCP 工具服务器在 WebUI 中调用

## 场景标签

 · 领域:LLM 推理基础设施/本地部署工具

## 证据(README 行号)

> L14: A cross-platform desktop application for launching and managing llama.cpp server instances with an intuitive graphi
> L16: Built with Avalonia UI and .NET 8.
> L111: ### Multi-Instance Server Management

## 星数曲线

```mermaid
xychart-beta
    title "pytraveler/LlamaServerLauncherAvalonia 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-11-29", "2026-11-30"]
    y-axis "stars" 78 --> 87
    line [79, 80, 79, 82, 83, 85, 86, 86]
```

2026-10-28 79 → 2026-11-30 86（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a180e31d043c` · [字段定义](../../DATASET.md)*
