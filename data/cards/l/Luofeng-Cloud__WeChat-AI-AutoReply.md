# Luofeng-Cloud/WeChat-AI-AutoReply

⭐ 321 · Python · AGPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/Luofeng-Cloud/WeChat-AI-AutoReply) · 个人维护 · 中文 README

**PC 微信用户的 AI 自动回复桌面工具**

运行于 Windows PC 微信的自动回复助手：通过 Win32 PostMessage/SendMessage 投递消息实现鼠标零移动的后台收发，借助虚拟离屏窗口与 DWM/PrintWindow 抓图保持隐形挂载；感知层由 NumPy 边缘投影校准分割线、ROI 裁剪 OCR 与三轨像素哈希缓存组成，OCR 引擎为本地 RapidOCR（ONNX Runtime）。回复由 OpenAI 标准协议接入的多家大模型 API 生成，内置 16 套人设预设、基于 BM25 的本地个人知识库、多模态识图与语音转文字，白名单机制仅对指定好友触发回复。通过 pip 安装依赖后从源码运行 GUI 或无界面守护进程。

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

- Win32 消息句柄投递实现后台收发，物理鼠标 0 移动
- 虚拟离屏窗口挂载，DWM/PrintWindow 高保真抓图
- RapidOCR 本地 ONNX Runtime 识别与三轨像素哈希缓存
- OpenAI 标准协议接入多家模型 API，含本地 BM25 知识库

## 适用场景

- 只对白名单好友自动回复微信消息
- 后台隐形挂载微信窗口不影响正常工作
- 接入自己的模型 API 生成贴合个人口吻的回复
- 上传本地文档构建个人知识库辅助回复

## 场景标签

`AI 助手` `RAG` `多模态` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L4: **基于视觉感知与 Win32 无痕挂载的 PC 微信 AI 自动回复**
> L42: - **🖼️ 多模态识图与语音自动转文字**
> L46:  原生支持 OpenAI 标准协议，可接入 **DeepSeek (V3/R1)**、**MiniMax**、**Qwen (通义千问)**、**Moonshot (Kimi)**、**智谱 GLM**、**ChatGPT (GP

## 星数曲线

```mermaid
xychart-beta
    title "Luofeng-Cloud/WeChat-AI-AutoReply 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 299 --> 318
    line [300, 303, 304, 306, 308, 309, 310, 311, 314, 315, 317]
```

2026-12-03 300 → 2026-12-17 317（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `161fa85adc55` · [字段定义](../../DATASET.md)*
