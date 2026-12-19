# nguyenminhhieu19nht/Yuuri-EDA

⭐ 3 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/nguyenminhhieu19nht/Yuuri-EDA) · [官网](https://nguyenminhhieu19nht.github.io/Yuuri-EDA/) · 个人维护 · 中文 README

**Windows 本地照片编辑工作室，结合浏览器调色与 Qwen AI 选区编辑**

Yuuri-EDA 运行在 Windows 电脑上的本地照片编辑器，将浏览器内的曝光、对比度、色温、阴影、饱和度调整与 ComfyUI 加载的 Qwen Image 2.1 结合，支持涂抹选区后用文字描述运行 AI 编辑，可用固定 seed 对比不同提示词。面向 Windows PC 与手机（自适应界面）用户，提供 Setup-Yuuri-EDA.bat 安装脚本与 Start-Yuuri-EDA.bat 启动脚本；可选集成 Ollama（qwen2.5vl:3b）做图像分析，可选通过 Tailscale Serve 供手机访问。编辑器本身采用 MIT 许可，模型权重各有独立许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器内曝光/对比度/色温/阴影/饱和度调整、裁剪与旋转，导出 PNG/JPEG
- 涂抹 Mask 选区后以文字描述驱动 Qwen Image 2.1 进行 AI 编辑，支持固定 seed 对比
- 可选集成 Ollama qwen2.5vl:3b 做图像分析
- 提供 bat 一键安装/启动脚本，Git 源码安装时自动下载运行时与模型

## 适用场景

- 在本地离线环境中修图而不上传照片
- 对照片局部选区用自然语言描述进行 AI 编辑
- 通过 Tailscale 在手机上访问 PC 端工作室

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L24: **Edit photos on your Windows PC.** Yuuri-EDA pairs browser-based colour adjustments with ComfyUI and Qwen Image 2.
> L29: 4. Paint the target in **Mask**. Open **Edit with AI**, describe the result and run. Keep the seed fixed when compa

## 星数曲线

```mermaid
xychart-beta
    title "nguyenminhhieu19nht/Yuuri-EDA 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5a7f5d214b4e` · [字段定义](../../DATASET.md)*
