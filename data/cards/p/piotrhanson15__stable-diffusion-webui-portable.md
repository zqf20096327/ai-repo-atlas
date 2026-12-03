# piotrhanson15/stable-diffusion-webui-portable

⭐ 247 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/piotrhanson15/stable-diffusion-webui-portable) · 个人维护

**Windows 免安装版 Stable Diffusion WebUI 分发包：解压即运行本地生图**

面向 Windows 10/11 (x64) 的 Stable Diffusion WebUI 预配置独立发行版，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，启动时无需配置全局 Python 环境或手动编译 C++ wheel。安装方式为下载 Release 页的安装命令或 .zip 离线压缩包并解压，通过 config/settings.json 配置后运行；同时提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点。模型文件、LoRA 与 workflow JSON 集中放在便携目录内。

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

- 预打包 CUDA 12.8/Triton/FlashAttention-2 运行时，免 Python 环境冲突与 C++ wheel 编译
- GGUF/FP8 低显存量化与内存卸载，覆盖 8GB–24GB NVIDIA RTX 显卡
- 一键启动浏览器 WebUI 与 OpenAI 兼容 API 端点
- checkpoints/LoRA/workflow JSON 集中管理的便携目录

## 适用场景

- 在 Windows 机器上免配置直接运行本地 Stable Diffusion 生图
- 用 8GB–16GB 显存的消费级 RTX 显卡通过量化方案降低显存占用
- 需要同时获得本地生图界面和 OpenAI 兼容 API 的场景

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Stable Diffusion WebUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with C
> L21: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "piotrhanson15/stable-diffusion-webui-portable 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 246 --> 256
    line [255, 247]
```

2026-12-02 255 → 2026-12-03 247（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `032d80259457` · [字段定义](../../DATASET.md)*
