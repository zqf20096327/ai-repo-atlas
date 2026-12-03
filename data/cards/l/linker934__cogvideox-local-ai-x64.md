# linker934/cogvideox-local-ai-x64

⭐ 158 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/linker934/cogvideox-local-ai-x64) · 个人维护

**CogVideoX 的 Windows x64 免安装整合包，本地生成视频**

为 Windows 10/11 x64 提供的 CogVideoX 预配置独立发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，无需配置全局 Python 环境或手动编译 C++ wheel。提供一键启动的本地浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，使用便携目录存放模型 checkpoint、LoRA 与工作流 JSON。安装方式为下载门户的安装命令或离线 .zip 解压，需 Visual C++ Redistributable（已捆绑）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 CUDA 12.8/Triton/FlashAttention-2 的免配置 Windows 环境
- GGUF 与 FP8 低显存量化，适配 8/12/16/24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携目录统一管理 checkpoint、LoRA 与工作流 JSON

## 适用场景

- 无独立显卡服务器的 Windows 机器上本地运行 CogVideoX 生成视频
- 避免 Python 环境冲突，解压即用的便携部署
- 通过 OpenAI 兼容 API 在本地调用视频生成接口

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **CogVideoX** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tri
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "linker934/cogvideox-local-ai-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 157 --> 166
    line [165, 158]
```

2026-12-02 165 → 2026-12-03 158（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `42c62bae84ab` · [字段定义](../../DATASET.md)*
