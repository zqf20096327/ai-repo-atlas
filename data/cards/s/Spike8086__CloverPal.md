# Spike8086/CloverPal

⭐ 27 · HTML · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Spike8086/CloverPal) · 个人维护 · 中文 README

**Android 离线 LLM 客户端：本地多角色扮演与语音识别**

完全离线运行的 Android LLM 客户端，基于 llama.cpp（ARMv8.4 DotProd 优化）在设备端推理 GGUF 模型。功能包括多角色群聊（2–3 个 AI 角色互相对话）的离线 Silly Tavern 模式、whisper.cpp 离线语音识别（99 种语言）、文档解析（txt/docx/pdf 读入上下文）、LaTeX 渲染、HTML 沙盒实时预览、会话管理与 HuggingFace/ModelScope 一键下载模型。提供 Android APK 下载，iOS 版本标注为即将推出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 设备端推理，数据不离开手机
- 多 AI 角色群聊的 Offline Silly Tavern 模式
- whisper.cpp 离线语音识别，自动检测 99 种语言
- 支持 Qwen3.5/Qwen3/Gemma/LLaMA 等 GGUF 架构与思考预算控制

## 适用场景

- 在 Android 手机上离线运行本地大模型聊天
- 让多个自定义 AI 角色在群聊中互相扮演对话
- 离线将语音转文字并送入本地模型处理
- 读取本地 docx/pdf 文档并基于其内容提问

## 场景标签

`聊天机器人` `语音识别` `文档解析` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L10: CloverPal is a hardcore, fully **offline** LLM client for Android. Powered by deeply optimized llama.cpp (ARMv8.4 D
> L23: - **Offline Silly Tavern** — Create characters with custom avatars and system prompts, then let them talk to each o

## 星数曲线

```mermaid
xychart-beta
    title "Spike8086/CloverPal 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-30", "2027-01-02"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-12-04 25 → 2027-01-02 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e284865b7480` · [字段定义](../../DATASET.md)*
