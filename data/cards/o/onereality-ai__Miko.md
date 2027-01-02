# onereality-ai/Miko

⭐ 303 · C# · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/onereality-ai/Miko) · [官网](https://www.youtube.com/@0neReality) · 组织维护

**Windows 桌面 3D AI 伴侣：本地大模型对话+双语音合成+口型同步**

运行于 Windows 桌面的实体化 AI 伴侣应用，通过 Ollama 接入本地大语言模型（如 qwen2.5、llama3），配合 Unity 无边框 3D 头像呈现对话。语音链路由 RealtimeSTT/Whisper 做识别，TTS 提供两种引擎：Fish Audio S2.1 Pro 云端 WebSocket 流式（需免费 API key、语音不占本地 GPU）与 GPT-SoVITS 本地离线神经语音克隆。内置带时间衰减与重要性评分的记忆系统、向量检索召回、音频分句流式传输与口型同步，支持 .vrm 自定义头像替换与智能家居 IoT 控制。仅支持 Windows，Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ollama 本地 LLM 对话 + Fish Audio/GPT-SoVITS 双语音引擎可选
- 记忆系统：时间衰减、重要性评分、重复抑制、向量检索召回
- Unity 3D 头像支持实时口型同步与 .vrm 模型即时替换
- 分句流式 TTS：LLM 未生成完即开始播放音频

## 适用场景

- 在 Windows 桌面养一个可语音对话的 3D 陪伴角色
- 用本地 GPT-SoVITS 离线语音克隆保障隐私
- 上传自己的 .vrm 模型作为桌面伴侣形象
- 通过语音或文字让助手控制智能家居设备

## 场景标签

`AI 助手` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L15: **Miko** is a real-time, interactive AI companion designed to live on your Windows desktop. She pairs local Large L
> L19: Miko features an animated borderless 3D Unity desktop avatar (`Miko_desktop`), persistent human-like conversation m

## 星数曲线

```mermaid
xychart-beta
    title "onereality-ai/Miko 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 296 --> 304
    line [297, 298, 299, 300, 301, 302, 303, 303]
```

2026-12-05 297 → 2027-01-02 303（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `59109c2f86ee` · [字段定义](../../DATASET.md)*
