# nhmelo/danteTL

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/nhmelo/danteTL) · 个人维护

**Windows 游戏实时屏幕翻译器：OCR 叠加+本地/云端 LLM 翻译**

面向 Windows 的开源实时游戏翻译工具：以点击穿透的屏幕叠加层显示翻译，读取日文及 34 种拉丁字母语言，输出 20 种语言。工作流程为捕获游戏窗口文本→OCR 识别→由本地模型（Gemma/PLaMo/Qwen 系列，可下载）或云端模型（OpenAI/Gemini/DeepSeek/Claude）翻译。提供便携版 ZIP 与源码运行两种方式，支持 NVIDIA CUDA 与 Vulkan 加速、快捷键控制、应用内更新。窗口化或无边框全屏模式运行游戏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OCR 识别日文与 34 种拉丁字母语言，输出 20 种语言
- 本地翻译模型推荐清单，含下载体积说明
- 支持 Ollama 本地服务器与四家云 API 接入
- NVIDIA CUDA/Vulkan 加速，提供 --cpu 回退启动

## 适用场景

- 玩日文游戏时实时翻译菜单与对话文本
- 无网络环境下用本地模型离线翻译游戏文本
- 在笔记本上玩拉丁字母语言游戏并译成母语

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: DanteTL translates on-screen game text in a click-through Windows overlay. It reads Japanese
> L20:  OpenAI, Gemini, DeepSeek or Claude API key and choose a model. To configure several, save each additional profile 
> L61: Manage translators in **Settings → Models**. For GPU acceleration, open **Settings →

## 星数曲线

```mermaid
xychart-beta
    title "nhmelo/danteTL 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 17 --> 42
    line [19, 26, 27, 28, 31, 32, 34, 35, 36, 37, 38, 40, 40]
```

2026-11-26 19 → 2026-12-25 40（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `3bd3465d543c` · [字段定义](../../DATASET.md)*
