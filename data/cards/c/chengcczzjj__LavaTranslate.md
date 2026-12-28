# chengcczzjj/LavaTranslate

⭐ 24 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/chengcczzjj/LavaTranslate) · 个人维护 · 中文 README

**截图原位翻译工具：保留排版翻译屏幕文字并帮写外语回复**

基于 Electron 的截图翻译应用，覆盖 Windows、Apple Silicon Mac 与 Android。用户按快捷键框选屏幕任意区域，译文直接覆盖在原文位置，匹配原字号、颜色、粗细与对齐。桌面版内置 PaddleOCR PP-OCRv6 本地识别（DirectML/CPU），可接入云视觉模型修正识别；翻译可接 ChatGPT 等 API，也可切换内置的腾讯混元 Hy-MT3-1.8B 离线引擎（附带精简 llama.cpp 运行时，模型按需下载或导入 .gguf）。另含回复助手，将用户母语回复译为对方语言发送。Windows/Mac 提供安装包，Android 提供调试签名测试 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截图译文原位覆盖，保留原字号、颜色、粗细与段落排版
- 桌面端内置 Hy-MT3-1.8B 离线翻译引擎，无需 API key
- 识别竖排 CJK 文本与漫画气泡，横向语言整行旋转 90° 排入气泡
- 回复助手：用母语写回复并译为对方语言

## 适用场景

- 阅读外语网页或文档时框选即译，不脱离原版面
- 与外语聊天对象沟通，用母语回复后发送译文
- 翻译日文漫画或竖排文本
- 无网络环境下离线翻译屏幕文字

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Drag over any part of your screen to translate it in place.
> L72: - **On-device OCR + vision or offline translation.** PaddleOCR PP-OCRv6 runs locally (DirectML GPU with CPU fallbac
> L94: - **One-switch setup, bundled engine.** The installer includes a trimmed `llama.cpp` (`llama-server`, ~12 MB) runti

## 星数曲线

```mermaid
xychart-beta
    title "chengcczzjj/LavaTranslate 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-28"]
    y-axis "stars" 18 --> 25
    line [19, 20, 21, 22, 23, 24, 24]
```

2026-11-29 19 → 2026-12-28 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `31c964dea1cb` · [字段定义](../../DATASET.md)*
