# lacquerflaky83/swarmui-cuda

⭐ 262 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/lacquerflaky83/swarmui-cuda) · 个人维护

**面向 Windows 用户的 SwarmUI 便携分发包：内置 CUDA 环境开箱即用**

自称 SwarmUI v3.6.1 的 Windows 10/11 x64 预配置独立分发版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免除全局 Python 环境冲突与手动编译。启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，提供模型与 LoRA 的便携目录组织。安装途径为发布页下载 .zip 解压或门户命令；声明面向 8–24GB 显存的 NVIDIA RTX GPU。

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

- 捆绑 CUDA 12.8/Triton/FlashAttention-2 的免编译便携环境
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF 与 FP8 低显存量化，声明适配 8/12/16/24GB RTX GPU
- checkpoint、LoRA、workflow JSON 集中于单个便携目录

## 适用场景

- 在 Windows 上免配置运行 SwarmUI 图像生成环境
- 低显存 RTX 显卡上用 GGUF/FP8 量化跑模型
- 用便携目录集中管理 checkpoints 与 LoRA

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **SwarmUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trito
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "lacquerflaky83/swarmui-cuda 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 261 --> 275
    line [274, 262]
```

2026-12-02 274 → 2026-12-03 262（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `444172aa9e2c` · [字段定义](../../DATASET.md)*
