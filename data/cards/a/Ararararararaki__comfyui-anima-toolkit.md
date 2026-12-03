# Ararararararaki/comfyui-anima-toolkit

⭐ 43 · JavaScript · GPL-3.0 · 推送 2026-11-25 · [GitHub](https://github.com/Ararararararaki/comfyui-anima-toolkit) · [官网](https://ararararararaki.github.io/comfyui-anima-toolkit/) · 个人维护 · 中文 README

**给 ComfyUI 用户的 Anima 出图全流程工具箱插件**

ComfyUI 自定义节点包加内置网页面板，覆盖五件事：LoRA 批量加载与本地管理（按 SHA256 匹配 Civitai 元数据与下载）、提示词管理（中英对照卡片、翻译、中文标签补全）、Danbooru 系六图源搜索画廊、output 目录缩略图画廊与 PNG 参数解析、多组提示词批量出图节点。另含 Prompt Agent（接入用户自配模型 API 做扩写）与 36,488 条本地角色库（离线选词，不调 LLM）。通过 ComfyUI-Manager 或 git clone 安装，需已有 ComfyUI，不做 LoRA 训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 批量 LoRA 加载器与本地管理：扫描目录、SHA256 匹配 Civitai、触发词自定义
- 六图源画廊：Danbooru/Civitai/Pixiv/Safebooru/yande.re/Konachan.net，部分免密钥
- 中英对照 Prompt 卡片库与多翻译源路由（本地词典/DeepLX/百度/MyMemory/Google/通义）
- 本地 AnimaDex 角色库 36,488 条，离线毫秒级选词拼接

## 适用场景

- 一次挂十几个 LoRA 并批量调权重出图
- 给本地 .safetensors 补预览图、作者和触发词
- 从 Danbooru/Pixiv 等图源搜参考图和画师风格
- 按提示词文件分组批量串行出图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: 给 ComfyUI 用的 Anima 工作流工具包。批量挂 LoRA、管理本地模型、搜图找参考、整理提示词、翻看历史出图，都收在一个插件里，另外配一个本地管理面板。
> L17: > 英文简介：TK Toolkit（2026-09 之前叫 Anima Toolkit，插件本身和 Registry id `anima-toolkit` 都没变）是 ComfyUI 的自定义节点包，外加一个内置网页面板。它管五件

## 星数曲线

```mermaid
xychart-beta
    title "Ararararararaki/comfyui-anima-toolkit 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-12-02", "2026-12-03"]
    y-axis "stars" 41 --> 44
    line [42, 43, 42, 43, 43]
```

2026-10-31 42 → 2026-12-03 43（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `8494c54a2cf7` · [字段定义](../../DATASET.md)*
