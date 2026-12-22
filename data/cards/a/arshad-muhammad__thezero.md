# arshad-muhammad/thezero

⭐ 4 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/arshad-muhammad/thezero) · 个人维护

**Windows/macOS 的语音+屏幕桌面 Agent，可接入多种模型**

一个运行在 Windows（标注支持 macOS）上的语音与屏幕 Agent：持续捕获麦克风与屏幕，本地 VAD 与唤醒/热键激活，混合 STT（云端或离线 parakeet/whisper），执行跨桌面应用与浏览器的多步操作。即时命令（打开应用/网页、滚动、切标签、音量）无需模型调用即时执行，复杂任务经 SafetyGate 风险检查后逐行执行，支持双击 Esc 或语音中断。密钥用 Windows DPAPI 加密，通过 Control Center（127.0.0.1:8768）配置 provider。需 Python 3.11+。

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

- 本地 VAD + 离线 STT（parakeet:v3、whisper-local）实现环境音不出本机
- 即时命令毫秒级执行，无需模型调用
- SafetyGate 风险检查与双击 Esc/语音硬件级中断
- 支持 gemini/openai/anthropic/openrouter/ollama 等多种 provider 规格

## 适用场景

- 用语音打开应用、网页并控制浏览器标签页
- 让 Agent 跨桌面应用执行多步任务（如打开浏览器搜索并总结页面）
- 在需要环境音隐私的场景下用离线唤醒词与本地识别使用语音助手

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: TheZero watches your screen, listens with local voice activity detection, and executes multi-step actions across des
> L41: 1. Open the Control Center page (`http://127.0.0.1:8768`) to pick your provider (`gemini:gemini-3.1-flash-lite`, `o
> L100: |Local LLMs|`ollama:qwen3-vl:8b`|Ollama, LM Studio, vLLM, OpenAI-compatible|

## 星数曲线

```mermaid
xychart-beta
    title "arshad-muhammad/thezero 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b8d4fb38e6f1` · [字段定义](../../DATASET.md)*
