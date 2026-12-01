# hypothesi/tauri-plugin-device-ai-apis

⭐ 15 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/hypothesi/tauri-plugin-device-ai-apis) · 个人维护

**让 Tauri 应用调用 iOS/Android/macOS/Windows 系统内置 AI API 的插件**

Tauri v2 插件与配套 Rust crate（device-ai），把操作系统内置的 AI/ML 能力封装为统一接口：语音识别与合成、OCR、条码/人脸检测、图像分类、语言识别与翻译、端侧 LLM 生成/流式/会话/工具调用。同一套 TypeScript 函数与错误结构跨平台使用，getCapabilities() 报告设备实际支持情况；浏览器回退到 Web Speech API，Linux 不支持。翻译与 LLM 需 macOS 26+/iOS 26+ 且启用 Apple Intelligence。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨平台统一 API：同一 TypeScript 函数与错误结构，getCapabilities() 检测能力
- 端侧 LLM（Apple FoundationModels）支持生成、流式、会话与内置工具
- 五个 Cargo feature（speech/vision/text/translation/llm）可裁剪桌面构建代码
- 另有 device-ai crate 供 macOS/Windows 桌面 Rust 直接调用

## 适用场景

- 为跨平台 Tauri 移动/桌面应用添加语音识别与朗读
- 在应用内做 OCR、条码与二维码识别、人脸检测
- 调用系统端侧 LLM 做文本生成与摘要，无需云端服务

## 场景标签

`语音识别` `OCR` `人脸识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L20: A Tauri v2 plugin for the AI APIs built into the operating system, plus a reusable
> L29: * **One API:** the same TypeScript functions and the same error shape on every platform.
> L156: Use the `device-ai` crate for direct Rust access on desktop, without Tauri. It has

## 星数曲线

```mermaid
xychart-beta
    title "hypothesi/tauri-plugin-device-ai-apis 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-29 15 → 2026-12-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `de0bc4065b3e` · [字段定义](../../DATASET.md)*
