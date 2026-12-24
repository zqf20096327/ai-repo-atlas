# ratneshjha/Clapboard

⭐ 78 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ratneshjha/Clapboard) · 个人维护

**把故事转成分镜、静帧和 AI 视频片段的本地应用**

一个运行在自己电脑上、通过浏览器使用的 Flask 应用：读取故事后由 LLM 写手切分场景、撰写对白（默认印地语）、生成图像提示词，再用 ComfyUI 本地工作流或 fal.ai/Ideogram 云服务生成静帧与 MiniMax H3 视频片段，最后拼接成片并导出 EDL/.srt 供 DaVinci Resolve 使用。支持角色一致性（照片参考、服装计划、180 度轴线规则）、草稿预渲染与风险提示。提供 Windows 安装包、便携 zip 与源码运行；Mac/Linux 仅作者自测过 Windows。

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

- 写手 LLM 可选 Ollama（离线）、Gemini 或 NVIDIA/OpenAI 兼容服务
- 视频片段通过 ComfyUI 本地 MiniMax H3 工作流或 fal.ai 云端生成
- 角色/服装/机位/构图一致性机制与镜头连续性检查
- 导出剪辑包（片段、EDL、镜头表）至 DaVinci Resolve

## 适用场景

- 把一个故事完整制作成短片
- 无高性能显卡时用云端方案试做影片
- 离线环境下用 Ollama + ComfyUI 生成分镜与视频

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Your story -> beats -> dialogue -> stills -> MiniMax H3 clips (ComfyUI or fal.ai) -> one finished film.
> L21: Clapboard itself is a small app that runs on your computer and opens in your browser. The writer can be Ollama (off

## 星数曲线

```mermaid
xychart-beta
    title "ratneshjha/Clapboard 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 72 --> 79
    line [73, 77, 78, 78]
```

2026-12-21 73 → 2026-12-24 78（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6bf4a59ba4bd` · [字段定义](../../DATASET.md)*
