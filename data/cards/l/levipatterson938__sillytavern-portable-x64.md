# levipatterson938/sillytavern-portable-x64

⭐ 239 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/levipatterson938/sillytavern-portable-x64) · 个人维护

**给 Windows 用户的 SillyTavern 免安装本地 AI WebUI 整合包**

该仓库提供自述为 SillyTavern v3.2.1 的 Windows 10/11 x64 便携分发：捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称免全局 Python 环境冲突与 C++ wheel 编译。启动本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与 workflow JSON 存放于同一便携目录。安装方式为 portal 页面的 setup 命令或下载 .zip 解压；README 未给出源码或包管理器安装途径。注意：本仓库内容与 SillyTavern 官方发布形态不一致，下载渠道与完整性无法从 README 核实。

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

- 捆绑 CUDA 12.8 / Triton / FlashAttention-2 / GGUF 与 FP8 量化运行时
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型、LoRA 与 workflow 目录结构

## 适用场景

- 在 Windows 上免安装运行本地 AI 聊天 WebUI
- 低显存 NVIDIA RTX 显卡上加载 GGUF/FP8 量化模型
- 本地起 OpenAI 兼容 API 端点供其他工具调用

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: **SillyTavern** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, T
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "levipatterson938/sillytavern-portable-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 238 --> 248
    line [247, 239]
```

2026-12-02 247 → 2026-12-03 239（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `de949e65f656` · [字段定义](../../DATASET.md)*
