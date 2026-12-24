# fenandoDesu/aikomate

⭐ 5 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/fenandoDesu/aikomate) · [官网](https://aikomate.com/) · 个人维护

**本地运行 AI 桌面伴侣：导入 VRM 角色对话**

基于 Electron 的桌面 AI 伴侣开源版，以源码分发。用户导入 VRM 头像到桌面，连接本机已安装的 Ollama 或 LM Studio 服务进行本地聊天，支持最多四个角色的群组回复、可选语音（Kokoro/Pocket TTS）与 Faster Whisper 麦克风转写，可选屏幕/窗口共享给本地视觉模型。对话、头像与历史数据仅存本机，模型端点仅接受回环地址。应用本身不含角色素材、动画或模型权重，需单独安装依赖与下载模型。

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

- 导入 VRM 头像并作为桌面伴侣交互（移动、抚摸）
- 连接本机 Ollama 或 LM Studio，端点仅限回环地址
- 可选本地语音：Kokoro/Pocket TTS 与 Faster Whisper 麦克风转写
- 最多四个角色的群组回复与可选屏幕共享给视觉模型

## 适用场景

- 在不联网的情况下与桌面虚拟角色聊天
- 给自己制作的 VRM 角色添加语音和对话能力
- 多个角色轮流参与的群组对话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L20: AikoMate Open Source is the **local-only desktop AI companion** edition of AikoMate. Your settings, imported avatar
> L18: Bring a VRM character onto your desktop, move them around, and start a conversation with a model running on your co

## 星数曲线

```mermaid
xychart-beta
    title "fenandoDesu/aikomate 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-20 3 → 2026-12-24 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `75b949de1bb6` · [字段定义](../../DATASET.md)*
