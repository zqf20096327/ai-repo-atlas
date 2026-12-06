# mirabarukaso/character_select_stand_alone_app

⭐ 673 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/mirabarukaso/character_select_stand_alone_app) · 个人维护

**动漫角色选择的独立出图客户端，接 ComfyUI/Forge API**

Electron 桌面应用，为 SDXL 系模型（waiIllustriousSDXL、waiANIMA 等）提供角色列表选择与提示词组装，通过 API 调用 ComfyUI 或 Forge Neo(WebUI) 出图，支持 Refiner、Regional Condition、ControlNet/IPA、ADetailer 等功能。附带 AI Prompt 面板：通过 OpenAI 兼容远程后端或本地 llama.cpp 服务生成/润色提示词，图像生成本身不调用语言模型。另提供 Chip Prompt、画框区域控制（Moss）、画廊 A/B 对比与可拖拽布局；thumbList 数据集从 HuggingFace 下载。需先部署图像 API 后端。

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

- 角色选择与标签辅助的提示词组装，支持 Danbooru 别名与译名
- AI Prompt 模板系统：远程 OpenAI 兼容 API 或本地 llama.cpp 后端，每模板独立参数
- Bounding Box 画框区域控制（最多 128 框，输出 Moss JSON）
- ComfyUI 与 Forge Neo 双后端，功能支持矩阵注明差异

## 适用场景

- 通过角色列表快速组装 SDXL 动漫角色的出图提示词
- 需要区域条件/双人构图时经 API 驱动 ComfyUI 生成
- 用本地或远程 LLM 生成并润色提示词后再出图

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L2: A Stand Alone App with AI prompt, Semi-auto Tag Complete and ComfyUI/Forge Neo(WebUI) API support.
> L101: Write or polish a prompt in the AI Prompt panel, then put the result into a prompt box yourself. Image generation 
> L122: * `Local` expects a llama.cpp server address, for example `http://127.0.0.1:8080/chat/completions`. Build llama.cp

## 星数曲线

```mermaid
xychart-beta
    title "mirabarukaso/character_select_stand_alone_app 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 637 --> 676
    line [640, 651, 652, 653, 655, 656, 658, 660, 661, 662, 664, 665, 666, 667, 668, 673]
```

2026-11-06 640 → 2026-12-06 673（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1ede16ca755c` · [字段定义](../../DATASET.md)*
