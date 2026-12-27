# sanyam47/unleash-agent

⭐ 34 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/sanyam47/unleash-agent) · 个人维护

**离线优先的本地语音 PC 操控与自主编码代理（Windows）**

面向 Windows PC 的离线优先 AI 助手：通过本地 Ollama 模型（1.5B–14B+）驱动语音交互（Silero VAD + faster-whisper、Piper TTS）、悬浮 3D HUD、Android 手机全双工通话与远程摄像头/麦克风控制。Agent Studio 提供 Vector-KV 神经记忆、仓库索引与工具执行；Model Forge 支持 Kaggle T4 QLoRA/DoRA 微调并产出 GGUF 导入 Ollama。自动生成代码经 6 层 DoD 门（AST、Docker 隔离测试、安全扫描）验证，硬件自适应 harness 按内存/显存分 5 档调节。非商业许可，商用需企业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Ollama 模型 + Silero VAD/faster-whisper 语音管线，全离线运行
- Android 全双工语音通话、远程摄像头/麦克风与 Tailscale 私有组网
- Vector-KV 记忆、Mount Repo 索引与 See→Act→Verify OS 控制环（UIA/CDP）
- 6 层 DoD 门与 Kaggle QLoRA 微调→GGUF→Ollama 的本地训练桥

## 适用场景

- 在断网或不愿付云费的笔记本上跑本地语音助手与编码代理
- 出门在外通过手机通话/遥控家里或工位的 Windows 电脑
- 用 Kaggle 免费 T4 微调本地模型并烘焙成 GGUF 导回 Ollama
- 自动生成的工作区需离线沙箱测试与安全扫描把关

## 场景标签

`AI 助手` `语音 Agent` `编码 Agent` `微调` · 领域:编码与开发

## 证据(README 行号)

> L7: **An offline-first AI OS pilot & Android companion (`v3.0.0`) with full-duplex voice calling, remote webcam/mic, Vec
> L52: * **Agent Studio:** Run local Ollama models with **Vector-KV: ON/OFF** neural PDF/photo memory, **Agentic: ON** too
> L91: * **6-Layer DoD Gate, Sim Lab & Self-Patcher:** Every generated workspace passes AST syntax, semantic layout parity

## 星数曲线

```mermaid
xychart-beta
    title "sanyam47/unleash-agent 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-27"]
    y-axis "stars" 28 --> 35
    line [29, 31, 32, 33, 34, 34]
```

2026-11-29 29 → 2026-12-27 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `226cf3b03c02` · [字段定义](../../DATASET.md)*
