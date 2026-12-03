# potter-digest/sora-desktop-fp8

⭐ 160 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/potter-digest/sora-desktop-fp8) · 个人维护

**预配置的 Windows 便携版视频生成工作室，一键启动 WebUI 与 API**

面向 Windows 10/11 x64 用户的自包含发行包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，无需全局 Python 环境或手动编译 C++ wheel 即可启动。提供浏览器工作室（127.0.0.1:7860）与 OpenAI 兼容 API 端点，以便携目录组织 checkpoints、LoRA 与 workflow JSON。获取方式为 Release 页面的安装命令或离线 .zip 解压，配置存于 config/settings.json。README 未展示源码结构与模型来源细节。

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

- 一键启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点
- 内置 CUDA 12.8/Triton/FlashAttention-2，免编译免环境冲突
- GGUF 与 FP8 量化，面向 8GB–24GB NVIDIA RTX 显存的低显存卸载
- 便携式模型与 LoRA 目录，统一存放权重与 workflow JSON

## 适用场景

- 在 Windows 上本地运行 Sora 视频生成工作流
- 通过 OpenAI 兼容 API 把本地生成能力接入其他程序
- 低显存 RTX 显卡上以 FP8/GGUF 量化运行生成

## 场景标签

`视频生成` `推理引擎` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L13: **Sora Desktop** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, 
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "potter-digest/sora-desktop-fp8 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 159 --> 170
    line [169, 160]
```

2026-12-02 169 → 2026-12-03 160（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `aa34fc201df9` · [字段定义](../../DATASET.md)*
