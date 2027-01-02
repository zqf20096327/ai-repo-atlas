# zoulux/Gecko

⭐ 4 · Swift · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/zoulux/Gecko) · 个人维护 · 中文 README

**macOS 截图/贴图/录屏工具，内置双引擎 OCR 与翻译**

纯 Swift/AppKit/ScreenCaptureKit 编写的 macOS 截图工具，功能包括多显示器即时截图与窗口/UI 控件识别、像素放大镜、矢量标注、F3 浮动贴图、滚动长截图、实时标注的 MP4/GIF 录屏。OCR 提供双引擎：默认离线的 Apple Vision，以及可连接任意 OpenAI 兼容视觉模型的 LLM 引擎（SSE 流式）；翻译优先用系统 TranslationSession，可回退到 LLM。基础功能无需录屏权限，124 项设置持久化为 YAML。仅支持 macOS 15+ Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多显示器截图、窗口与 UI 控件检测、像素放大镜取色
- 双引擎 OCR：离线 Apple Vision 或 OpenAI 兼容视觉 LLM（SSE 流式）
- 滚动长截图与实时标注的 MP4/GIF 录屏（5–60 FPS）
- 归档约 1.8 MB，全部 124 项偏好持久化为带注释 YAML

## 适用场景

- 替代截图贴图工作流，多显示器下截图、贴图、标注
- 从截图/贴图中提取文字、解码二维码并自动翻译
- 录制带实时标注的教学或演示 GIF/MP4
- 本地部署视觉模型做离线 OCR 与翻译

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3:  Native macOS Screenshot, Floating Pin, Scrolling Capture, Live Screen/GIF Recorder, and Dual-Engine OCR &amp; Trans
> L78:  - **OpenAI-Compatible Multimodal LLM**: Connects to any `/v1/chat/completions` vision model (OpenAI, Qwen-VL, Gemi

## 星数曲线

```mermaid
xychart-beta
    title "zoulux/Gecko 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-31 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9615f0c2cfc5` · [字段定义](../../DATASET.md)*
