# ZD-AI-Lab/ReachyStudio

⭐ 4 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ZD-AI-Lab/ReachyStudio) · [官网](https://icon.zhiding.cn/special/ai/robot/index.html) · 组织维护 · 中文 README

**面向 Reachy Mini Wireless 机器人的本地优先中文语音对话 Web 控制台**

由至顶 AI 实验室开发的 Web 控制台，为 Reachy Mini Wireless 提供中文语音交互、拍照看图理解和动作控制。语音识别（sherpa-onnx/豆包 ASR）、对话（Ollama/方舟）、视觉、语音合成（CosyVoice/豆包 TTS）各环节可分别选用本地或云端组件，并支持通过 MCP 将外部 Agent 接入机器人动作工具。安装需 Python 3.12 与 uv，全本地方案以 DGX Spark GB10 为基线；不含跨会话长期记忆与持续视频理解，演示用曲库与音色库初始为空。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音识别、对话、视觉、语音合成四环节均可分别选择云端或本地组件
- 通过 MCP 将外部 Agent 接入机器人的语音、视觉和动作工具
- 支持唤醒、连续追问、插话打断、听声转向与音色上传
- 提供环境检测脚本与 demo/cloud/local 三种配置档案

## 适用场景

- 让 Reachy Mini 机器人用中文讲解展品并回答追问
- 在本地 GPU 设备上搭建不依赖云端的语音交互机器人
- 把已有的 MCP Agent 接到机器人上控制动作与语音

## 场景标签

`语音 Agent` `语音合成` `语音识别` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L11: ReachyStudio 由至顶 AI 实验室开发，面向 Reachy Mini Wireless。你可以让机器人讲解展品、回答追问、看一眼手里的物品，或通过 MCP 把自己的 Agent 接到机器人上。语音、对话和视觉服务可分别
> L62: |环节|云端选项|本地选项|
> L64: |语音识别|豆包 ASR|sherpa-onnx 两阶段识别|

## 星数曲线

```mermaid
xychart-beta
    title "ZD-AI-Lab/ReachyStudio 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-28 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4f62d7a99055` · [字段定义](../../DATASET.md)*
