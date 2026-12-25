# chengcczzjj/LavaTranslate

⭐ 24 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/chengcczzjj/LavaTranslate) · 个人维护 · 中文 README

**截图原位翻译工具：保留排版，用母语回复外语聊天**

基于 Electron 的截图翻译应用，将译文按原字号、颜色、对齐方式直接覆盖在原文位置，保留图标、代码、URL 等技术 token。支持本地 PaddleOCR 识别与云端视觉模型纠错；桌面端内置 llama.cpp 运行时与腾讯混元 Hy-MT3-1.8B 模型实现完全离线翻译（Vulkan/Metal/CPU），也可连接 ChatGPT 等 API。提供聊天回复助手，输入母语后以对方语言发送。提供 Windows/Android 安装包与 Apple Silicon Mac 版本。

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

- 原位翻译保留字号、加粗、对齐与图文混排布局
- 桌面端离线翻译：捆绑 llama.cpp 运行时 + Hy-MT3-1.8B，无需 API key
- 竖排 CJK 与漫画气泡检测，横排语言旋转 90° 排入气泡
- 回复助手：读外语消息、写母语回复并翻译发送

## 适用场景

- 阅读外语网页或文档时框选屏幕区域原位翻译
- 用母语回复外语聊天、私信或邮件
- 离线环境下翻译屏幕文字
- 翻译漫画对话框并保持原排版

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L5:  Drag over any part of your screen to translate it in place.
> L72: - **On-device OCR + vision or offline translation.** PaddleOCR PP-OCRv6 runs locally (DirectML GPU with CPU fallbac
> L94: - **One-switch setup, bundled engine.** The installer includes a trimmed `llama.cpp` (`llama-server`, ~12 MB) runti

## 星数曲线

```mermaid
xychart-beta
    title "chengcczzjj/LavaTranslate 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-25"]
    y-axis "stars" 16 --> 25
    line [17, 18, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-26 17 → 2026-12-25 24（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `33b372b243bb` · [字段定义](../../DATASET.md)*
