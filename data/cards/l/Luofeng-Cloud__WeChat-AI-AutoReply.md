# Luofeng-Cloud/WeChat-AI-AutoReply

⭐ 309 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Luofeng-Cloud/WeChat-AI-AutoReply) · 个人维护 · 中文 README

**PC 微信 AI 自动回复助手：视觉感知+白名单自动回消息**

面向 Windows PC 微信用户的 AI 自动回复工具：通过 DWM/PrintWindow 离屏抓图与 RapidOCR 本地识别捕获新消息，用 Win32 消息句柄投递发送回复，鼠标零移动、窗口可离屏隐形。接入 OpenAI 兼容协议 API 生成回复，内置 BM25 本地知识库检索、16 套人设模板、多模态识图与语音转文字；白名单机制物理阻断群聊与非好友消息。需配置 api_key 与白名单，提供 GUI 控制台与无界面两种运行方式。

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

- Win32 PostMessage/SendMessage 消息投递实现鼠标 0 移动后台发送
- RapidOCR 本地 ONNX 识别 + 三轨像素哈希缓存减少重复 OCR
- 内置 BM25 本地知识库检索（.txt/.md/.docx/.csv/.pdf）
- 白名单防火墙阻断群聊/服务号/陌生人消息

## 适用场景

- 给指定好友配置个性化 AI 自动回复
- 在个人知识库基础上回答咨询消息
- 后台离屏挂载微信不影响正常使用电脑

## 场景标签

`AI 助手` `RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L4: **基于视觉感知与 Win32 无痕挂载的 PC 微信 AI 自动回复**
> L45: - **🌐 主流大模型无缝兼容**

## 星数曲线

```mermaid
xychart-beta
    title "Luofeng-Cloud/WeChat-AI-AutoReply 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 299 --> 310
    line [300, 303, 304, 306, 308, 309, 309]
```

2026-12-03 300 → 2026-12-12 309（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6fae93b80ce0` · [字段定义](../../DATASET.md)*
