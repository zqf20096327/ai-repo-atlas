# crismakes/Seven

⭐ 157 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/crismakes/Seven) · [官网](https://appseven.top/) · 个人维护 · 中文 README

**原生 macOS 菜单栏工具：AI 翻译、截图标注与本机 OCR**

面向 macOS 14+（Apple Silicon 与 Intel）的菜单栏效率工具，将选区/输入/截图翻译、Translate & Replace、区域与滚动截图、录屏、悬浮钉图、取色器与本机 OCR 集成于一体。翻译内置 Apple Translation、有道、Google 与离线英中词典，并支持接入 OpenAI、Claude、Gemini、DeepSeek 等兼容 API 与自定义提示词；OCR 默认离线运行于本机（Apple Vision），可选接视觉模型重识别。提供 seven:// URL scheme 及 PopClip、Raycast、快捷指令集成，含隐私策略声明与源码构建指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 选区、输入面板与截图三种翻译入口，支持 Translate & Replace 一键替换
- Apple Vision 离线 OCR，多栏排版自动排序，可选视觉模型重识别
- 滚动截图最长 60,000 像素，录屏输出 MP4/GIF
- seven:// URL scheme 与 PopClip、Raycast、快捷指令集成

## 适用场景

- 阅读外文网页或聊天时快捷划词翻译并回填原文位置
- 截图后标注步骤、遮盖敏感信息并贴在屏幕上层参考
- 从图片或字幕中离线提取文字送入翻译
- 通过 URL scheme 把翻译/OCR 接入自己的快捷指令工作流

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5:  A native macOS menu bar utility for AI translation, screenshot annotation, and on-device OCR.
> L33: - **Multiple services, AI prompts, and history** — Apple Translation, Youdao, Google, and an offline English–Chines
> L75: - **On-device OCR and smart layout** — Apple Vision recognizes text offline, no internet needed. Select text direct

## 星数曲线

```mermaid
xychart-beta
    title "crismakes/Seven 星数(近 13 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 68 --> 165
    line [76, 84, 89, 100, 111, 114, 117, 121, 125, 133, 137, 144, 157]
```

2026-12-10 76 → 2026-12-26 157（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3b1059234a1f` · [字段定义](../../DATASET.md)*
