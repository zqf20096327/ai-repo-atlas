# Ararararararaki/comfyui-anima-toolkit

⭐ 46 · JavaScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Ararararararaki/comfyui-anima-toolkit) · [官网](https://ararararararaki.github.io/comfyui-anima-toolkit/) · 个人维护 · 中文 README

**ComfyUI 的 Anima/SD 一体化工具包：LoRA 管理与出图辅助**

ComfyUI 自定义节点包加内置网页面板，覆盖五类日常操作：批量 LoRA 加载与本地管理（按 SHA256 匹配 Civitai 元数据、扫描目录、自动补预览）、提示词管理（中英对照卡片、翻译、中文标签补全）、六个图源的 Danbooru 系画廊搜索、Outputs 出图目录整理与参数解析、多组提示词串行批量出图节点。附带 TK Prompt Agent（用户自配模型 API 做提示词扩写）与 AnimaDex 本地角色库（36,488 个角色，本地选词拼接，不调用 LLM）。通过 ComfyUI-Manager 或 git clone 安装，依赖 ComfyUI 运行环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 批量 LoRA 加载器：批量启用、拖拽调权重、触发词自动输出
- 六个图源画廊：Danbooru/Civitai/Pixiv/Safebooru/yande.re/Konachan.net
- AnimaDex 本地角色库离线选词，中英联想毫秒级
- 批量提示词节点按文件分组串行出图，附 AI 撰写 skill

## 适用场景

- 在 ComfyUI 里一次挂十几个 LoRA 并批量调权重
- 给本地 .safetensors 匹配 Civitai 预览图和触发词
- 搜 Danbooru/Pixiv 图找画师风格参考
- 把 output 目录整理成带参数解析的画廊

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L15: 给 ComfyUI 用的 Anima 工作流工具包。批量挂 LoRA、管理本地模型、搜图找参考、整理提示词、翻看历史出图，都收在一个插件里，另外配一个本地管理面板。
> L19: > 英文简介：TK Toolkit（2026-09 之前叫 Anima Toolkit，插件本身和 Registry id `anima-toolkit` 都没变）是 ComfyUI 的自定义节点包，外加一个内置网页面板。它管五件
> L122: 在节点菜单搜索 `TK Prompt Agent`（`TK/prompt`），设置兼容模型 API，选择 Anima 或 Krea 2，用中文创建、修改提示词；第二路 STRING 输出连接 CLIP Text Encode。支

## 星数曲线

```mermaid
xychart-beta
    title "Ararararararaki/comfyui-anima-toolkit 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-09", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 41 --> 47
    line [42, 43, 44, 45, 46, 46]
```

2026-11-26 42 → 2026-12-25 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `70ee5e2b8ef4` · [字段定义](../../DATASET.md)*
