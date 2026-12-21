# evanlong-me/nvidia-anthropic-proxy

⭐ 39 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/evanlong-me/nvidia-anthropic-proxy) · 个人维护 · 中文 README

**让 Claude Code 使用 NVIDIA NIM 及 OpenAI 兼容 API 的代理**

部署在 Cloudflare Workers 上的 TypeScript 代理，将 Claude Code 发出的 Anthropic 格式请求转换为 OpenAI 兼容格式并转发到 NVIDIA NIM 上游，支持流式 SSE、thinking 块、工具调用与多模态图像输入。采用透传模式，可访问 NVIDIA NIM 上的全部模型；无公开托管实例，需用户自行部署，NVIDIA API key 存于用户自己的 Cloudflare 账户。通过 git clone 后 npm 脚本部署，需 Node.js >= 22.12.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Anthropic 格式到 OpenAI 兼容格式的请求转换
- 支持流式 SSE、thinking 块、工具调用与多模态图像输入
- 透传模式支持全部 NVIDIA NIM 模型
- 可选 AUTH_TOKEN 保护代理端点

## 适用场景

- 让 Claude Code 接入 NVIDIA NIM 上的开源模型
- 在 Cloudflare 边缘网络自托管个人 API 代理
- 将上游切换为其他 OpenAI 兼容 API 端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: A Cloudflare Worker proxy written in TypeScript that enables Claude Code to use NVIDIA NIM API (and other OpenAI-com
> L82: ```
> L83: Claude Code (Anthropic format)

## 星数曲线

```mermaid
xychart-beta
    title "evanlong-me/nvidia-anthropic-proxy 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-12", "2026-12-17", "2026-12-21"]
    y-axis "stars" 37 --> 41
    line [40, 39, 38, 39, 39]
```

2026-11-22 40 → 2026-12-21 39（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `70028a876bae` · [字段定义](../../DATASET.md)*
