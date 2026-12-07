# Luofeng-Cloud/WeChat-AI-AutoReply

⭐ 306 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/Luofeng-Cloud/WeChat-AI-AutoReply) · 个人维护 · 中文 README

**PC 微信 AI 自动回复助手：视觉感知+Win32 无痕挂载**

面向 PC 微信用户的自动回复工具：通过屏幕视觉感知（RapidOCR 本地识别 + 分轨像素哈希缓存）读取新消息，经 Win32 消息句柄投递完成输入与发送，窗口可离屏挂载后台运行。提供白名单防火墙、按好友定制人设、本地 BM25 检索的个人知识库、照片识图与语音转文字回复。以 Python 源码形式分发，需克隆仓库后 pip 安装依赖并配置 API key；README 声明仅供学习研究使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Win32 消息句柄投递实现鼠标 0 移动的后台收发
- RapidOCR 本地 ONNX Runtime 识别 + 三轨哈希缓存降低重复 OCR
- 白名单防火墙、双重二次校验与重定向熔断机制
- 本地个人知识库（BM25 召回）与多模态识图、语音转文字

## 适用场景

- 为白名单好友提供 AI 自动回复同时不干扰本人使用电脑
- 上传个人文档构建本地知识库供回复引用
- 自动回复好友发来的图片、表情包与语音消息

## 场景标签

`AI 助手` `RAG` `多模态` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L23: - **👁️ 毫秒级双轨视觉感知**
> L43:  原生支持 OpenAI 标准协议，可接入 **DeepSeek (V3/R1)**、**MiniMax**、**Qwen (通义千问)**、**Moonshot (Kimi)**、**智谱 GLM**、**ChatGPT (GP
> L106: 1. 本项目仅供技术交流与计算机视觉/自动化技术学习研究使用；

## 星数曲线

```mermaid
xychart-beta
    title "Luofeng-Cloud/WeChat-AI-AutoReply 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 299 --> 307
    line [300, 303, 304, 306]
```

2026-12-03 300 → 2026-12-07 306（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `f2b4e7f9a036` · [字段定义](../../DATASET.md)*
