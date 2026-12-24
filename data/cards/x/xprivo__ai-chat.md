# xprivo/ai-chat

⭐ 142 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/xprivo/ai-chat) · [官网](https://www.xprivo.com/) · 组织维护

**自托管的隐私优先 AI 聊天与搜索界面**

开源的 AI 聊天界面与独立搜索引擎，自称可作为 ChatGPT、Perplexity 等的替代。核心机制：聊天默认存储在浏览器本地，跨设备同步采用端到端加密，Private Mode 提供基于机密计算远程证明的加密推理；支持接入任意 OpenAI 兼容 API 端点（自带 API key 或本地模型），提供工作区、可分享的 AI Experts、文件上传（PDF/CSV/Excel/Word，可选 OCR）、带来源引用的网页搜索等功能。技术栈为 React 18 + TypeScript + Vite，采用 AGPL-3.0-or-later 许可，同时提供托管版（免费额度+PRO 付费层）。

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

- 接入任意 OpenAI 兼容 API 端点，支持本地或外部模型
- 浏览器端加密的多设备同步与机密计算上的加密推理（远程证明）
- 文件处理（PDF/CSV/Excel/Word/图片）与 @mention 系统
- 无账号要求，聊天默认本地存储，Private Mode 下提示词在浏览器内加密

## 适用场景

- 自托管一个无账号、不上传聊天记录的 AI 对话界面
- 用自有 API key 接入多家模型并按工作区组织对话
- 团队共享加密文件夹与专用 AI 助手
- 需要带来源引用的 AI 网页搜索

## 场景标签

`聊天机器人` `AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L7: xPrivo is an open-source AI chat interface and an independent privacy-first search engine. Use it as a ChatGPT, Perp
> L60: - **Provider agnostic**: Connect any OpenAI-compatible API endpoint.
> L65: Whether you are a developer, researcher, team or privacy-conscious user, xPrivo gives you a clean, modern interface

## 星数曲线

```mermaid
xychart-beta
    title "xprivo/ai-chat 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-13", "2026-12-14", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 136 --> 143
    line [138, 137, 138, 139, 140, 141, 142, 142]
```

2026-11-25 138 → 2026-12-24 142（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `32ee7c45d04a` · [字段定义](../../DATASET.md)*
