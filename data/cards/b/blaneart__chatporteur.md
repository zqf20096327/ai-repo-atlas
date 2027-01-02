# blaneart/chatporteur

⭐ 11 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/blaneart/chatporteur) · 个人维护

**在 48GB Mac 本地运行 Mistral 5 Nano/Flash 的原生聊天应用**

用 Swift 和 Metal 构建的原生 Mac 应用、CLI 与本地 API，用于在 48GB Apple Silicon Mac 上本地运行 Mistral 5 Nano（95B）与 Flash（422B）。利用 MoE 架构只加载高频专家、其余从 SSD 读取，实验性 SSD 流式使 422B 模型可在笔记本运行。提供聊天、图片读取、语音听写、LoRA 适配器热切换，并通过本地 API 服务器提供 OpenAI 与 Anthropic 格式接口。限制：仅支持 macOS 15+ 的 Apple Silicon，未公证需手动放行，Flash 推理较慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE 专家按需加载与 SSD 流式，48GB 内存运行 422B 模型
- 本地 API 服务器兼容 OpenAI 与 Anthropic 两种 API 格式
- LoRA/rsLoRA 适配器热切换，支持从 Hugging Face 导入
- 本地语音听写，音频不出设备

## 适用场景

- 在 Mac 上离线运行大参数本地模型进行对话
- 通过本地 API 让其他开发工具接入本地模型
- 为 Nano/Flash 加载社区 LoRA 适配器改变回答风格

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L6:  A native Mac app, CLI and local API, built in Swift and Metal.
> L121: You can point other apps at the model you've loaded. Turn on **Inspector → Local API
> L122: server → Serve OpenAI & Anthropic API**. It only listens on your Mac, and it doesn't

## 星数曲线

```mermaid
xychart-beta
    title "blaneart/chatporteur 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 8, 10, 10]
```

2026-12-28 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3e1f22491bac` · [字段定义](../../DATASET.md)*
