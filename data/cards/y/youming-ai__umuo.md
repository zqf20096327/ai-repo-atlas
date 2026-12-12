# youming-ai/umuo

⭐ 7 · Swift · GPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/youming-ai/umuo) · [官网](https://umuo.app) · 个人维护 · 中文 README

**给 macOS 用户的 BYOK 划词/截图/语音翻译工具**

运行在 Apple Silicon Mac 上的免费开源翻译工具，提供六项功能：划词翻译、输入框译文替换（闪电替换）、小窗输入翻译、截图 OCR 翻译、本地语音转写与语音翻译。采用纯 BYOK 模式，用户在设置中填入自有模型 API Key，Key 存于系统 Keychain，请求从本机直连所配端点；截图识别用 Apple Vision 本机完成，语音首次使用时从 Hugging Face 下载约 560 MB 本机转写模型。以 dmg 安装包分发，亦可用 Xcode、rustup 与 Bun 从源码构建；快捷键可自定义，支持 PopClip 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词、替换、输入、截图、语音转写与语音翻译六种交互
- 纯 BYOK：Key 存 Keychain，请求本机直连供应商端点
- 截图用 Apple Vision 本机识别，语音本机转写后即删录音
- 快捷键全部可自定义，提供 PopClip 扩展

## 适用场景

- 在任意 App 里选中文字后快捷翻译并在原位替换
- 对不可复制文字用截图 OCR 翻译
- 按快捷键口述并整理成文字写回输入框

## 场景标签

`OCR` `语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **macOS 翻译与语音表达工具 · 免费开源 · 自带模型 Key**
> L20: |划词翻译|⌃⌃|选中文字，译文出现在鼠标旁的浮窗|
> L39: 1. 打开 umuo，在「设置 › 引擎」选择供应商并保存 API Key；本地模型填端点与模型名。

## 星数曲线

```mermaid
xychart-beta
    title "youming-ai/umuo 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6 --> 9
    line [7, 8, 7, 7]
```

2026-12-03 7 → 2026-12-12 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6c6c7c72c737` · [字段定义](../../DATASET.md)*
