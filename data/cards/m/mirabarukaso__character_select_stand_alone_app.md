# mirabarukaso/character_select_stand_alone_app

⭐ 684 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mirabarukaso/character_select_stand_alone_app) · 个人维护

**角色选择与提示词辅助的独立桌面应用，对接 ComfyUI/WebUI 生图**

基于 Electron 的独立角色选择应用：内置角色缩略图列表与半自动标签补全，支持 Chip 提示词编辑、画廊 A/B 对比、Moss 图像区域 Bounding Box 标注，并通过 API 将合并后的提示词提交到 ComfyUI 或 Forge Neo(WebUI) 生成图像。AI Prompt 面板可调用远程 OpenAI 兼容接口或本地 llama.cpp 服务撰写/润色提示词，但图像生成本身不调用语言模型。缩略图数据集从 HuggingFace 自动下载，提供 One-Click 打包版，也可 git clone 后以 npm 运行。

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

- 面向 waiIllustriousSDXL、waiANIMA 等模型的角色选择列表，支持自建 thumbList
- Chip 提示词与半自动标签补全，Danbooru 类别与别名/译名查找
- AI Prompt 面板支持 OpenAI 兼容远程后端与 llama.cpp 本地后端，含三种模板
- 兼容性表覆盖 Refiner、Regional Condition、ControlNet/IPA、ADetailer 等功能

## 适用场景

- 从角色列表挑选角色并生成对应提示词，提交 ComfyUI 生图
- 用 AI 模板把场景简述转写为逗号分隔的 Danbooru 标签
- 在画布上框选多个区域做 Moss 图像的区域化生成
- 画廊内滑动对比两张生成图的差异

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L2: A Stand Alone App with AI prompt, Semi-auto Tag Complete and ComfyUI/Forge Neo(WebUI) API support.
> L99: ## AI Prompt
> L121: * `Local` expects a llama.cpp server address, for example `http://127.0.0.1:8080/chat/completions`. Build llama.cp

## 星数曲线

```mermaid
xychart-beta
    title "mirabarukaso/character_select_stand_alone_app 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 665 --> 685
    line [666, 667, 668, 673, 674, 673, 675, 676, 677, 678, 679, 680, 681, 682, 683, 682, 683, 684, 684]
```

2026-12-03 666 → 2027-01-02 684（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6078ff49604a` · [字段定义](../../DATASET.md)*
