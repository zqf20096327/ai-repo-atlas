# AyushPandey218/swift-speak

⭐ 35 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/AyushPandey218/swift-speak) · 个人维护

**本地语音听写应用：Windows 下 Whisper 离线转文字并自动输入**

基于 Tauri + Rust 的 Windows 本地听写应用，调用打包内置的 whisper.cpp 可执行文件在设备上完成语音转文字，音频不离开本机。通过全局热键（默认 F8）在任意应用中启动听写，转写文本自动输入到当前活动窗口。安装包捆绑模型与推理引擎，无需额外配置；开发需 Node.js v20+、Rust 与 Windows C++ 构建工具。针对 NVIDIA GPU（RTX 4060+）优化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 whisper.cpp 引擎转写，音频不上传云端
- 全局热键 F8 在任意应用中启动听写并自动输入文本
- 安装包捆绑模型与引擎，安装即用
- Tauri + Rust 后端，React + TypeScript 前端

## 适用场景

- 在聊天或邮件应用中用语音快速输入文字
- 不想让语音数据离开本机的听写需求
- 编码时语音输入代码注释或片段

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L8: **Swift Speak** is a minimalist, high-performance local dictation application built for speed and privacy. By levera
> L12: - **🔒 100% Private**: All transcription is done locally on your device. Your audio never leaves your machine.
> L31: - **AI Engine**: A bundled `whisper.cpp` main executable acting as a local inference server.

## 星数曲线

```mermaid
xychart-beta
    title "AyushPandey218/swift-speak 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 32 --> 36
    line [33, 35, 35]
```

2026-12-03 33 → 2026-12-07 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9e9618deada7` · [字段定义](../../DATASET.md)*
