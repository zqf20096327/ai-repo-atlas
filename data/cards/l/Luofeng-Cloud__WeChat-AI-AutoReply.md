# Luofeng-Cloud/WeChat-AI-AutoReply

⭐ 314 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/Luofeng-Cloud/WeChat-AI-AutoReply) · 个人维护 · 中文 README

**给 PC 微信用户提供白名单内 AI 自动回复的桌面工具**

通过 Win32 消息投递与虚拟离屏窗口挂载，在鼠标零移动、窗口可离屏的前提下对微信 PC 端做视觉感知与自动回复：NumPy 边缘投影校准界面分区，RapidOCR（本地 ONNX Runtime）识别新消息，按白名单触发大模型生成回复，支持图片直传多模态模型与语音转文字。内置 PySide6 控制台、16 套人设模板与本地 BM25 轻量 RAG 知识库。需源码运行，仅面向 Windows 与微信 3.x/4.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Win32 PostMessage/SendMessage 后台发送，鼠标零移动
- RapidOCR 本地识别 + 三轨像素哈希缓存减少 OCR 次数
- 白名单防火墙仅回复指定好友，阻断群聊与订阅号
- 内置 16 套人设模板与本地 BM25 轻量 RAG 知识库

## 适用场景

- 工作时段自动回复白名单好友的私聊消息
- 让 AI 按我的人设口吻回复微信好友
- 上传文档建本地知识库让回复引用我的资料

## 场景标签

`聊天机器人` `RAG` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L4: **基于视觉感知与 Win32 无痕挂载的 PC 微信 AI 自动回复**
> L26:  - **RapidOCR 本地高频引擎**：纯本地 ONNX Runtime 毫秒级文字切片识别，新消息极速捕获，支持连发聚合应答。
> L46:  原生支持 OpenAI 标准协议，可接入 **DeepSeek (V3/R1)**、**MiniMax**、**Qwen (通义千问)**、**Moonshot (Kimi)**、**智谱 GLM**、**ChatGPT (GP

## 星数曲线

```mermaid
xychart-beta
    title "Luofeng-Cloud/WeChat-AI-AutoReply 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 299 --> 315
    line [300, 303, 304, 306, 308, 309, 310, 311, 314]
```

2026-12-03 300 → 2026-12-15 314（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `5485de7f2210` · [字段定义](../../DATASET.md)*
