# mirabarukaso/character_select_stand_alone_app

⭐ 668 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mirabarukaso/character_select_stand_alone_app) · 个人维护

**AI 角色选择与提示词生成桌面应用，对接 ComfyUI/WebUI 出图**

基于 Electron 的独立应用：提供角色缩略图列表选择（默认基于 waiIllustriousSDXL_v160，可切换 waiANIMA 等 thumbList 并从 HuggingFace 自动下载）、芯片式提示词编辑、半自动标签补全、画廊 A/B 对比、区域标注（Bounding Box/Moss）等。图像生成本身通过 ComfyUI 或 Forge Neo（WebUI）API 完成，AI Prompt 面板则调用 OpenAI 兼容远程接口或本地 llama.cpp server 生成/润色提示词，生图不调用语言模型。需先配置图像 API 接口再启动。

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

- 角色 thumbList 选择与半自动标签补全（Danbooru 别名/译名）
- 芯片式提示词编辑：固定/拖拽/权重编辑，与文本混合生成
- AI Prompt 三模板：Tag scene / Natural scene / Character natural，支持远程 OpenAI 兼容后端与本地 llama.cpp
- ComfyUI 与 Forge Neo 双后端：Refiner、Regional Condition、ControlNet/IPA、ADetailer 等能力对照表

## 适用场景

- 为 SDXL 系模型按角色快速拼装提示词并生成图片
- 用画布矩形标注做区域控制/多人构图（Moss）
- 通过 AI 模板把简短描述润色为扩散模型可用的提示词

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L2: A Stand Alone App with AI prompt, Semi-auto Tag Complete and ComfyUI/Forge Neo(WebUI) API support.
> L121: * `Remote` expects an OpenAI-compatible base URL and an API key. A base such as `https://nano-gpt.com/api/v1` is c
> L122: * `Local` expects a llama.cpp server address, for example `http://127.0.0.1:8080/chat/completions`. Build llama.cp

## 星数曲线

```mermaid
xychart-beta
    title "mirabarukaso/character_select_stand_alone_app 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 638 --> 670
    line [644, 640, 651, 652, 653, 655, 656, 658, 660, 661, 662, 664, 665, 666, 667, 668]
```

2026-11-02 644 → 2026-12-05 668（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cafc9bff9720` · [字段定义](../../DATASET.md)*
