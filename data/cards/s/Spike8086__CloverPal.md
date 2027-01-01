# Spike8086/CloverPal

⭐ 27 · HTML · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Spike8086/CloverPal) · 个人维护 · 中文 README

**Android 离线 LLM 客户端，支持多角色群聊扮演**

面向 Android 的完全离线 LLM 客户端，基于针对 ARMv8.4 DotProd 优化的 llama.cpp 在设备端推理，数据不出手机。功能包括 HTML 实时预览、.txt/.docx/.pdf 文档读入上下文、KaTeX 数学渲染、基于 whisper.cpp 的 99 语言离线语音识别，以及多角色群聊的 Offline Silly Tavern 模式。通过 HuggingFace/ModelScope 一键下载或外部直读导入 GGUF 模型。iOS 版标注为即将推出。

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

- llama.cpp（ARMv8.4 DotProd 优化）设备端 GGUF 推理
- whisper.cpp 离线语音识别，自动检测 99 种语言
- Offline Silly Tavern 多角色群聊（2–3 个 AI 角色）
- 7 语言界面与主题自定义

## 适用场景

- 在 Android 手机上无需网络运行本地 GGUF 模型对话
- 创建多个角色让它们在群聊中互相扮演对话
- 把 PDF/DOCX 文档读入聊天上下文提问

## 场景标签

`聊天机器人` `文档问答` `语音识别` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L10: CloverPal is a hardcore, fully **offline** LLM client for Android. Powered by deeply optimized llama.cpp (ARMv8.4 D
> L23: - **Offline Silly Tavern** — Create characters with custom avatars and system prompts, then let them talk to each o

## 星数曲线

```mermaid
xychart-beta
    title "Spike8086/CloverPal 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-30", "2027-01-01"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-12-03 24 → 2027-01-01 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `52d81d2aa49b` · [字段定义](../../DATASET.md)*
