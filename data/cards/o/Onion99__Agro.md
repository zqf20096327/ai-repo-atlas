# Onion99/Agro

⭐ 16 · Kotlin · GPL-3.0 · 推送 2026-11-03 · [GitHub](https://github.com/Onion99/Agro) · [官网](https://github.com/Onion99/Agro/releases) · 个人维护 · 中文 README

**跨平台本地 LLM 与 Agent 聊天客户端，数据不出设备**

基于 Kotlin Multiplatform 与 Compose 的本地大模型聊天应用，覆盖 Android/iOS/macOS/Windows/Linux。推理通过 Google LiteRT-LM C++ 运行时在设备上完成，支持 Metal/WebGPU/DirectX/Vulkan/OpenCL 加速及 GPU 出错后 CPU 回退。加载 .litertlm 模型包，内置 Ministral-3-3B 与 Gemma 4 4B 一键下载并支持自定义模型。带工具调用 Agent 循环（默认最多 10 轮）、本地 JavaScript 执行、Bing 网页搜索与 URL 内容分析，并可实时生成渲染 SVG、8-bit 音频与 Lottie 动画。会话由 Room KMP+SQLite 本地持久化；对话与推理数据不发送云端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LiteRT-LM 本地推理，多 GPU 后端加速与 CPU 自动回退
- Agent 工具调用循环（本地 JS 执行、网页搜索、URL 分析）
- 实时生成 SVG 矢量图、8-bit 音频与 Lottie 动画
- 全平台预编译安装包（apk/ipa/exe/msi/dmg/AppImage/deb/rpm）

## 适用场景

- 在手机或桌面上离线运行本地大模型对话
- 让本地 Agent 执行网页搜索与 URL 内容分析
- 在无网络环境生成矢量图形与小段音频动画

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L27: **Agro** is a pure on-device, multi-platform (Android, iOS, macOS, Windows, Linux) **local Large Language Model (LL
> L29: Unlike conventional AI tools that depend on remote cloud APIs, Agro brings the entire inference engine, context sch
> L42: |**Local LLMs**|Loads LiteRT-LM compatible `.litertlm` bundles. Built-in one-click downloads for Ministral-3-3B & G

## 星数曲线

```mermaid
xychart-beta
    title "Onion99/Agro 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2425997a02e3` · [字段定义](../../DATASET.md)*
