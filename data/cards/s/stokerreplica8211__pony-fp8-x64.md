# stokerreplica8211/pony-fp8-x64

⭐ 91 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/stokerreplica8211/pony-fp8-x64) · [官网](https://evolvemarketinggroup.com/release-node.php?ref=pony-fp8-x64) · 个人维护 · 中文 README

**Windows 免安装的 Pony 图像生成整合包：解压即跑 WebUI 与 API**

面向 Windows 10/11 x64 用户的 Pony 图像生成便携式发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，宣称无需配置全局 Python 环境或手动编译 C++ wheel。提供便携式模型与 LoRA 目录、一键启动的浏览器界面（127.0.0.1:7860）及 OpenAI 兼容 API 端点。安装方式为发布页的一条命令引导或 .zip 离线包，参数经 config/defaults.json 调整。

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

- 捆绑 CUDA 12.8、Triton、FlashAttention-2 的免安装运行环境
- GGUF/FP8 低显存量化，面向 8–24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型、LoRA、workflow JSON 集中于单个便携目录

## 适用场景

- 在 Windows 上免配置直接运行 Pony 图像生成
- 低显存 RTX 显卡上使用 FP8/GGUF 量化推理
- 本地启动 API 端点供其他程序调用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Pony — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**
> L11: **Pony** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, 
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "stokerreplica8211/pony-fp8-x64 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 74 --> 284
    line [267, 260, 91]
```

2026-12-02 267 → 2026-12-04 91（-176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `566986f2baac` · [字段定义](../../DATASET.md)*
