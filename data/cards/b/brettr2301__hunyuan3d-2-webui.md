# brettr2301/hunyuan3d-2-webui

⭐ 171 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/brettr2301/hunyuan3d-2-webui) · 个人维护 · 中文 README

**为 Windows 用户打包的 Hunyuan3D-2 3D 生成便携整合包**

面向 Windows 10/11 x64 用户的 Hunyuan3D-2 预配置整合分发：捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声明无需全局 Python 环境或手动 C++ wheel 编译。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型与 LoRA 文件集中在便携目录管理。针对 8-24GB 显存的 NVIDIA RTX GPU 提供量化与显存卸载方案。安装方式为下载 .zip 解压或使用安装命令。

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

- 预配置 Windows x64 整合包，捆绑 CUDA 12.8 与 Triton，无需手动编译
- GGUF/FP8 低显存量化，面向 8-24GB 显存的 NVIDIA RTX GPU
- 一键启动 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型与 LoRA 目录管理

## 适用场景

- 在 Windows 本地运行 Hunyuan3D-2 生成 3D 模型
- 低显存显卡上通过 GGUF/FP8 量化运行生成流程
- 通过本地 API 端点把 3D 生成接入其他工具

## 场景标签

 · 领域:3D 内容生成

## 证据(README 行号)

> L13: **Hunyuan3D-2** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, T
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L63: `ollama` · `hunyuan3d-2 windows 11` · `tai hunyuan3d-2 full x64` · `hunyuan3d-2 免安装 专业版 2026` · `download hunyuan3d

## 星数曲线

```mermaid
xychart-beta
    title "brettr2301/hunyuan3d-2-webui 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 170 --> 177
    line [176, 171]
```

2026-12-02 176 → 2026-12-03 171（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `455c30a784bb` · [字段定义](../../DATASET.md)*
