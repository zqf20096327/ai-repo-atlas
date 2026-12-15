# lakshaybhushan/nextjs-nvidia-chatbot

⭐ 14 · TypeScript · 推送 2026-12-10 · [GitHub](https://github.com/lakshaybhushan/nextjs-nvidia-chatbot) · [官网](https://nvidia-nim.vercel.app) · 个人维护

**基于 Next.js 与 NVIDIA NIM API 的开源 AI 聊天机器人模板**

提供 Next.js 14 App Router 构建的聊天应用模板，通过 NVIDIA NIM API 获取模型并进行推理，Vercel AI SDK 实现服务端到客户端的流式响应输出。内置针对 NIM 免费额度（每用户 1000 credits）的自定义限流器（每 IP 每小时 10 次请求），UI 采用 shadcn/ui 与 Tailwind CSS。仅包含文本生成模型，可通过修改代码添加更多 NIM 模型。支持 Vercel 一键部署或本地用 bun 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 NVIDIA NIM API 获取模型列表并推理
- Vercel AI SDK 流式聊天响应
- 自定义限流器（每 IP 每小时 10 次请求）
- 内置 Gemma、Llama 3、Nemotron、Granite 等文本模型

## 适用场景

- 搭建基于 NVIDIA NIM 模型的网页聊天应用
- 作为 Next.js 14 + Vercel AI SDK 的项目起点
- 体验 NVIDIA NIM 免费额度的模型推理

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: An open-source AI chatbot app template built with Next.js, the Vercel AI SDK and NVIDIA NIM.
> L23: This template uses the NVIDIA NIM API to fetch the models and make inferences. The Vercel AI SDK is used to stream 

## 星数曲线

```mermaid
xychart-beta
    title "lakshaybhushan/nextjs-nvidia-chatbot 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-15"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-12 14 → 2026-12-15 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b4a2bfa5e94c` · [字段定义](../../DATASET.md)*
