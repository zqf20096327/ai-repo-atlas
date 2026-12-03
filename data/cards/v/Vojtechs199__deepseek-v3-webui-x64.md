# Vojtechs199/deepseek-v3-webui-x64

⭐ 207 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Vojtechs199/deepseek-v3-webui-x64) · 个人维护

**DeepSeek V3 的 Windows x64 便携打包分发，本地运行 WebUI 与 API**

将 DeepSeek V3 以预配置、自包含形式打包为 Windows 10/11 x64 发行版，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，免全局 Python 环境冲突与手动编译。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，含模型与 LoRA 便携目录。安装方式为门户页面提供的安装命令或下载 .zip 离线压缩包解压，最低 4GB 内存（建议 8GB+）。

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

- 预捆绑 CUDA 12.8 与 Triton 的免配置 Windows x64 运行环境
- GGUF/FP8 低显存量化，面向 8GB/12GB/16GB/24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型、LoRA 与 workflow JSON 的便携目录组织

## 适用场景

- 在 Windows 上免环境配置直接本地运行 DeepSeek V3
- 通过浏览器界面与本地模型对话生成内容
- 需要 OpenAI 兼容 API 端点接入本地模型

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: **DeepSeek V3** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, T
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "Vojtechs199/deepseek-v3-webui-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 206 --> 217
    line [216, 207]
```

2026-12-02 216 → 2026-12-03 207（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `9f0872b1a19a` · [字段定义](../../DATASET.md)*
