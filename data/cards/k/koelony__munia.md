# koelony/munia

⭐ 36 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/koelony/munia) · [官网](https://koelony.com/munia/) · 个人维护 · 中文 README

**macOS/Windows 语音键盘：任意应用中口述、润色与翻译**

开源（MIT）语音键盘应用，按快捷键说话后输出清理后的文本：去除填充词、应用自我纠正、加标点并粘贴到光标处，支持口译翻译与对高亮文本提问。内置 whisper.cpp 做语音识别、llama.cpp server 做 AI 润色，一键按硬件下载模型并做 SHA-256 校验；也可接自有服务器或 OpenAI 兼容服务与云 API（自带 key，可选）。无账号、无遥测。macOS 提供 DMG，Windows 提供安装包/便携 ZIP，macOS 可源码构建（需 Rust、Node.js 22.12+、Xcode CLI、CMake）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用中快捷键口述，输出去填充、加标点的干净文本并粘贴
- 内置 whisper.cpp 语音识别 + llama.cpp server 润色，一键按硬件下载模型
- 语言预设 + 路由器：按检测语言套用各语言书写规则
- 最多三种翻译目标语言，说话途中按键切换

## 适用场景

- 在任意应用里用语音代替打字输入文本
- 口述同时实时翻译成多种目标语言
- 对屏幕上选中的文本用语音提问或改写
- 粤语等语言的语音输入场景（含香港粤语预设与微调模型）

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L19: Munia is a voice keyboard for macOS and Windows. Hold or tap a shortcut and speak. Munia turns your
> L99: whisper.cpp handles speech recognition inside the app,

## 星数曲线

```mermaid
xychart-beta
    title "koelony/munia 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 26 --> 37
    line [27, 28, 29, 31, 32, 33, 34, 36, 36]
```

2026-11-28 27 → 2026-12-22 36（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `501e1398ee35` · [字段定义](../../DATASET.md)*
