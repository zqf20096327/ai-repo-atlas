# mirabarukaso/character_select_stand_alone_app

⭐ 674 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/mirabarukaso/character_select_stand_alone_app) · 个人维护

**面向 ComfyUI/WebUI 用户的独立角色选择与提示词组装出图工具**

Electron 桌面应用，配合 ComfyUI/Forge Neo(WebUI) API 使用：提供基于 waiIllustriousSDXL/waiANIMA 等 thumbList 的角色选择列表（数据自 HuggingFace 下载）、半自动标签补全、Chip Prompt 芯片式提示词编辑、画廊 A/B 滑块对比、Moss 区域条件边界框绘制。AI Prompt 面板可调用 OpenAI 兼容远程后端或本地 llama.cpp server 生成/润色提示词，出图本身不调用语言模型。安装支持 One-Click 整合包或 git clone 后 npm install 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色选择列表与半自动标签补全，thumbList 可自建
- AI Prompt 面板支持 OpenAI 兼容远程与 llama.cpp 本地两种后端
- Moss 区域条件边界框：画布绘制矩形生成结构化区域提示
- A/B 滑块对比、图像信息查看与可拖拽 UI 布局

## 适用场景

- 为动漫图像生成快速选取角色并组装提示词
- 用本地或远程语言模型把简短描述扩写成 SDXL 提示词
- 多人（Couple）/区域条件生成时绘制边界框控制构图

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L2: A Stand Alone App with AI prompt, Semi-auto Tag Complete and ComfyUI/Forge Neo(WebUI) API support.
> L99: ## AI Prompt
> L100: Write or polish a prompt in the AI Prompt panel, then put the result into a prompt box yourself. Image generation 

## 星数曲线

```mermaid
xychart-beta
    title "mirabarukaso/character_select_stand_alone_app 星数(近 17 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 649 --> 676
    line [651, 652, 653, 655, 656, 658, 660, 661, 662, 664, 665, 666, 667, 668, 673, 674, 674]
```

2026-11-08 651 → 2026-12-08 674（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e4bffa7e211f` · [字段定义](../../DATASET.md)*
