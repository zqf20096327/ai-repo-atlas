# UsboKirishima/poki

⭐ 6 · C · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/UsboKirishima/poki) · 个人维护

**Linux 上的离线优先 C 语言语音助手：本地采集、VAD 与语音识别**

以守护进程 pokid 与 CLI 客户端 poki 组成的本地语音接口：通过 Unix socket 通信，提供按键说话采集、能量 VAD、本地模型语音转写（内置固定词表分类器与可选 whisper.cpp GGML 引擎）、唤醒词激活、确定性的意/英音量/媒体/时间意图匹配，以及可选的 LLM 兜底回答。默认无网络连接、无遥测、音频不落盘；核心构建仅需 C11 编译器与 make，ALSA 采集、Whisper、LLM、GTK4 浮窗均为可选构建。项目处于早期开发，尚无安装包与 TTS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地语音转写双引擎：C 实现的固定词表分类器与可选 whisper.cpp GGML 模型
- 默认离线：无遥测、无网络连接，音频仅在会话期间于内存中处理
- 唤醒词激活与确定性意/英意图匹配，动作经 allowlist 助手执行
- 可选 LLM 兜底回答（WITH_CURL 构建），支持 openai/anthropic/gemini/deepseek/xai/local 提供商凭证

## 适用场景

- 在 Linux 桌面上用语音控制音量、静音、媒体播放与查询时间日期
- 离线环境下做本地按键说话的语音转写
- 为注重隐私的本地语音助手开发提供可读的 C 模块化参考实现

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L60: - Offline speech-to-text with two experimental engines:
> L64:  `whisper.cpp` GGML model.
> L73: - Opt-in LLM answers for unmatched commands (`llm.enabled`, requires a

## 星数曲线

```mermaid
xychart-beta
    title "UsboKirishima/poki 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-30 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bf113bb7b242` · [字段定义](../../DATASET.md)*
