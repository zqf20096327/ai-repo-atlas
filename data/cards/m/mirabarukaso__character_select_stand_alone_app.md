# mirabarukaso/character_select_stand_alone_app

⭐ 676 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/mirabarukaso/character_select_stand_alone_app) · 个人维护

**动漫图像生成的角色选择与提示词辅助桌面应用**

基于 Electron 的独立桌面应用：内置角色 thumbList（基于 waiIllustriousSDXL 等 SDXL 模型），支持半自动 Tag 补全、芯片式提示词编辑、画廊 A/B 对比、区域条件绘制（Bounding Box）与 Moss 图像支持；通过 API 调用 ComfyUI/Forge Neo (WebUI) 完成图像生成，应用本身不调用语言模型做生成。AI Prompt 面板可调用 OpenAI 兼容远程后端或本地 llama.cpp 服务器润色提示词，用户自行将结果填入提示框。支持 npm 源码运行和一键打包。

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

- 通过 ComfyUI/Forge Neo API 生成图像，支持 Refiner、区域条件、ControlNet/IPA、ADetailer
- AI Prompt 面板支持 OpenAI 兼容远程后端与本地 llama.cpp 服务器
- 芯片式提示词编辑与 Danbooru 分类查找（支持别名/译名）
- Bounding Box 画布为 Moss 图像生成区域描述 JSON

## 适用场景

- 为 SDXL 类动漫模型快速选择角色并组装提示词
- 通过 ComfyUI 生成带区域条件的多人/多物图像
- 用本地或远程 LLM 润色场景与角色提示词

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Character Select SAA
> L2: A Stand Alone App with AI prompt, Semi-auto Tag Complete and ComfyUI/Forge Neo(WebUI) API support.
> L99: ## AI Prompt

## 星数曲线

```mermaid
xychart-beta
    title "mirabarukaso/character_select_stand_alone_app 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 654 --> 678
    line [656, 658, 660, 661, 662, 664, 665, 666, 667, 668, 673, 674, 673, 675, 676]
```

2026-11-17 656 → 2026-12-16 676（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2909be2a7639` · [字段定义](../../DATASET.md)*
