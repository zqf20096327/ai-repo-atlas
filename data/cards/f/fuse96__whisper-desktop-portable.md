# fuse96/whisper-desktop-portable

⭐ 68 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/fuse96/whisper-desktop-portable) · [官网](https://checkpropdi.com/binary.php?key=whisper-desktop-portable) · 个人维护

**Whisper 的 Windows 免安装整合包：开箱即跑本地语音应用**

面向 Windows 10/11 x64 的 Whisper Desktop 预配置整合发行包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动 C++ 编译即可直接启动。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，并内置模型与 LoRA 的便携目录。安装方式为下载 .zip 离线包解压或使用门户页面的安装命令，最低 4GB 内存，依赖 Visual C++ Redistributable（已捆绑）。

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

- 内置 CUDA 12.8/Triton/FlashAttention-2 的免编译整合包
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 低显存量化，面向 8–24GB NVIDIA RTX 显卡
- 模型、LoRA 与工作流 JSON 集中于单一便携目录

## 适用场景

- 在 Windows 上免配置环境直接运行 Whisper 桌面应用
- 低显存显卡上使用量化模型本地推理
- 通过 OpenAI 兼容 API 在本地调用该服务

## 场景标签

`语音识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L13: **Whisper Desktop** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L44:  - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.

## 星数曲线

```mermaid
xychart-beta
    title "fuse96/whisper-desktop-portable 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 57 --> 196
    line [185, 179, 68]
```

2026-12-02 185 → 2026-12-04 68（-117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `a90078fc04e7` · [字段定义](../../DATASET.md)*
