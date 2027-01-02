# pytraveler/LlamaServerLauncherAvalonia

⭐ 91 · C# · MIT · 推送 2027-01-01 · [GitHub](https://github.com/pytraveler/LlamaServerLauncherAvalonia) · 个人维护

**跨平台桌面应用：图形化管理 llama.cpp llama-server 实例**

基于 Avalonia UI 与 .NET 10 构建的桌面程序，用于启动和管理 llama.cpp 的 llama-server 实例：提供启动配置档案、llama.cpp 构建更新、HuggingFace 模型下载、基于 GGUF 元数据的显存占用估算与多实例管理。内置基准测试与自动参数优化器，按生成速度、吞吐或最小显存等目标试跑参数组合。通过解析 `llama-server --help` 检测当前二进制支持的参数，支持 Windows、Linux、macOS。使用本产品需自备 llama-server 二进制（可从应用内下载）与 .NET 10 运行环境。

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

- 读取 GGUF 元数据与张量表，给出分项显存估算与启动前适配判定
- 多实例服务器管理：启停/重启/卸载、健康轮询、实时 token/s 统计
- 基准测试优化器：按目标自动调参（GPU 层数、MoE 布局、缓存类型等）
- 应用内 HuggingFace 下载器，支持断点续传与门控仓库 token

## 适用场景

- 本地运行 llama.cpp 服务器并通过图形界面调整参数
- 同时管理多个不同模型配置的服务器实例
- 在下载模型前评估其能否装进当前显存
- 对本地 LLM 服务做基准测试并对比不同配置的运行结果

## 场景标签

 · 领域:本地 LLM 推理运行/桌面工具

## 证据(README 行号)

> L14: A cross-platform desktop application for launching and managing llama.cpp server instances with an intuitive graphi
> L16: Built with Avalonia UI and .NET 10.
> L25: - **Executable Path** — Select the `llama-server` binary, or download llama.cpp directly from the app

## 星数曲线

```mermaid
xychart-beta
    title "pytraveler/LlamaServerLauncherAvalonia 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-28", "2027-01-02"]
    y-axis "stars" 87 --> 91
    line [88, 89, 90, 90]
```

2026-12-04 88 → 2027-01-02 90（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7bca44d8ff15` · [字段定义](../../DATASET.md)*
