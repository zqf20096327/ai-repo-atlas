# Itsvks17/localai-mobile

⭐ 3 · 推送 2026-12-06 · [GitHub](https://github.com/Itsvks17/localai-mobile) · [官网](https://darkryoshin.gumroad.com/l/localai-mobile) · 个人维护

**React Native 离线 GGUF LLM 移动应用起步套件**

基于 Expo 52、React Native 0.76.9 与 TypeScript 的商业起步套件，通过 llama.rn 在 iOS/Android 设备本地运行量化 GGUF 模型，宣称完全离线、零 API 费用。内置模型下载器、6 种系统提示 persona、相机 OCR 与 PDF/DOCX 本地解析、SQLite 每 2 秒存档实现断点续传，并含自定义 C++ 解码补丁控制发热与 OOM。付费版本提供完整源码、119 个测试与三级商业授权；免费提供 Android 演示 APK 供购前验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.rn 本地推理，支持 Llama 3.2 / Qwen 2.5 / Gemma 2 / DeepSeek-R1 Distill / SmolLM2 GGUF 模型
- 自定义 C++ duty-cycle 节流，控制发热与低内存杀进程崩溃
- Android 前台服务支持后台流式输出与续传，SQLite 原子检查点
- 设备端 OCR 识别与 PDF（64 页）/DOCX 本地文本提取

## 适用场景

- 为独立开发的应用构建完全离线的移动端聊天/助手功能
- 在无网络环境下做文档 OCR 与本地文本提取
- 参考芯片性能矩阵选择目标机型的模型与上下文配置

## 场景标签

`OCR` `聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: **LocalAI Mobile** is a production-ready **Expo 52**, **React Native 0.76.9**, and **TypeScript** starter kit to la
> L34: * Powered by native **`llama.rn`** bindings with GPU/CPU acceleration.
> L142: |**Tier 1: Single App License**|Full production source code, native C++ patches, background service modules, 119 t

## 星数曲线

```mermaid
xychart-beta
    title "Itsvks17/localai-mobile 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `489cd8bfbd04` · [字段定义](../../DATASET.md)*
