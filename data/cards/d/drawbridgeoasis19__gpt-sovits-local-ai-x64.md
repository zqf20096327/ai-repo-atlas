# drawbridgeoasis19/gpt-sovits-local-ai-x64

⭐ 279 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/drawbridgeoasis19/gpt-sovits-local-ai-x64) · 个人维护

**给 Windows 用户的 GPT-SoVITS 语音合成免配置整合包**

GPT-SoVITS 的预配置 Windows x64 便携发行版，打包 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称无需全局 Python 环境或手动编译 C++ wheel 即可启动。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型检查点、LoRA 与工作流 JSON 集中在单一便携目录。通过 Release 页面获取安装命令或下载离线 zip 解压运行，配置文件为 config/settings.json。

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

- 内置 CUDA 12.8 与 Triton 的即开即用 Windows x64 环境
- GGUF/FP8 量化内存卸载，面向 8–24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- FlashAttention-2/SageAttention 加速注意力内核

## 适用场景

- 在 Windows 本地离线运行 GPT-SoVITS 做语音合成
- 希望跳过 Python 环境与编译步骤直接使用
- 通过 OpenAI 兼容 API 将本地 TTS 接入其他程序

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L13: **GPT-SoVITS** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tr
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L41: 1. **Open the Release Portal**: Click **Open GPT-SoVITS Setup & Download Portal (v2.5.6)** at the top of this page.

## 星数曲线

```mermaid
xychart-beta
    title "drawbridgeoasis19/gpt-sovits-local-ai-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 277 --> 302
    line [300, 279]
```

2026-12-02 300 → 2026-12-03 279（-21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `aa11f0b4b21d` · [字段定义](../../DATASET.md)*
