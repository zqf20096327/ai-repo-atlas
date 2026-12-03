# protobufrafters13/fooocus-fp8

⭐ 238 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/protobufrafters13/fooocus-fp8) · 个人维护 · 中文 README

**Fooocus 的 Windows 便携整合包：免配置直接运行本地文生图**

该项目提供 Fooocus v3.4.9 的 Windows 10/11 x64 免安装分发版，内置 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，解压即可启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点。安装方式为下载页面上的安装命令或离线 zip 压缩包解压；依赖 Visual C++ Redistributable（已捆绑），最低 4 GB 内存，面向 8–24 GB 显存的 NVIDIA RTX GPU。配置经 config/settings.json 调整。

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

- 免安装便携包，无需全局 Python 环境或手动编译 C++ wheel
- 内置 CUDA 12.8/Triton/FlashAttention-2 运行环境
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 低显存量化，覆盖 8/12/16/24 GB RTX GPU

## 适用场景

- 在 Windows 上不装 Python 环境直接本地运行 Fooocus 生成图像
- 低显存（8GB 起）RTX 显卡上以 FP8/GGUF 量化运行模型
- 通过本地 OpenAI 兼容 API 端点调用图像生成

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Fooocus** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trito
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "protobufrafters13/fooocus-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 237 --> 250
    line [249, 238]
```

2026-12-02 249 → 2026-12-03 238（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `14b29a333742` · [字段定义](../../DATASET.md)*
