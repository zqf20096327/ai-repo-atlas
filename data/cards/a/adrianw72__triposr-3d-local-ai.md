# adrianw72/triposr-3d-local-ai

⭐ 71 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/adrianw72/triposr-3d-local-ai) · 个人维护 · 中文 README

**面向 Windows 用户的三维生成 AI 桌面版分发包**

该仓库提供一个预配置、自包含的 Windows 10/11（x64）分发版本，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译 C++ wheel 即可直接启动。提供一键启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，含模型与 LoRA 便携目录组织。安装通过外部发布门户下载安装命令或离线 zip 压缩包完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 运行时的便携式打包
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 量化支持 8GB 至 24GB NVIDIA RTX 显存的显存卸载
- 模型 checkpoint、LoRA 与 workflow JSON 集中于便携目录

## 适用场景

- 在无独立 GPU 开发环境的 Windows 机器上本地运行三维生成模型
- 通过本地 API 端点供其他程序调用生成功能
- 便携目录方式管理模型与工作流文件

## 场景标签

 · 领域:AI 应用/三维生成

## 证据(README 行号)

> L13: **TripoSR 3D** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tr
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L35: |**Memory**|4 GB RAM minimum (8 GB+ recommended)|

## 星数曲线

```mermaid
xychart-beta
    title "adrianw72/triposr-3d-local-ai 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 59 --> 207
    line [195, 188, 71]
```

2026-12-02 195 → 2026-12-04 71（-124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `54e03af974b7` · [字段定义](../../DATASET.md)*
