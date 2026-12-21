# Luofeng-Cloud/WeChat-AI-AutoReply

⭐ 325 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Luofeng-Cloud/WeChat-AI-AutoReply) · 个人维护 · 中文 README

**PC 微信 AI 自动回复助手：视觉感知+Win32 无痕挂载**

面向 Windows PC 微信的自动回复桌面工具：通过 DWM/PrintWindow 离屏截图与 RapidOCR（ONNX Runtime 本地推理）感知新消息，用 PostMessage/SendMessage 句柄投递完成发送，全程鼠标 0 移动且窗口可隐藏于离屏区域。内置 PySide6 控制台，提供人设模板、白名单防火墙、基于 BM25 的本地轻量 RAG 知识库与多模态识图；通过 OpenAI 协议接入多家大模型 API。仅支持微信 3.x/4.x 桌面版，README 含免责声明。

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

- Win32 消息句柄发送，鼠标 0 移动，窗口可离屏隐形挂载
- RapidOCR 本地 ONNX Runtime 识别 + 三轨像素哈希缓存减少 OCR 次数
- 白名单防火墙阻断群聊/公众号/陌生人，双重校验防串发
- 本地 BM25 轻量 RAG 知识库与 16 套人设模板

## 适用场景

- 微信 PC 端挂机时让 AI 代回白名单好友消息
- 用个人文档搭建本地知识库辅助回复
- 自动识图回复照片/表情包与语音转文字消息

## 场景标签

`AI 助手` `RAG` `OCR` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4: **基于视觉感知与 Win32 无痕挂载的 PC 微信 AI 自动回复**
> L45: - **🌐 主流大模型无缝兼容**
> L46:  原生支持 OpenAI 标准协议，可接入 **DeepSeek (V3/R1)**、**MiniMax**、**Qwen (通义千问)**、**Moonshot (Kimi)**、**智谱 GLM**、**ChatGPT (GP

## 星数曲线

```mermaid
xychart-beta
    title "Luofeng-Cloud/WeChat-AI-AutoReply 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 298 --> 327
    line [300, 303, 304, 306, 308, 309, 310, 311, 314, 315, 317, 321, 324, 325]
```

2026-12-03 300 → 2026-12-21 325（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4e1af60589f1` · [字段定义](../../DATASET.md)*
