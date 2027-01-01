# AnonymoDGH/Qwen-Reverse

⭐ 11 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/AnonymoDGH/Qwen-Reverse) · [官网](https://pypi.org/project/qwen-reverse/) · 个人维护

**逆向实现的 chat.qwen.ai 异步 Python 客户端，无需官方密钥**

逆向工程实现的异步 Python 客户端，复刻 chat.qwen.ai 网页端调用流程：文本对话、流式思维链推理、OpenAI 风格工具调用、图片/视频生成、文件上传视觉分析与 TTS。匿名模式无需账号令牌；针对阿里云 WAF 提供 bx-ua 签名生成、浏览器模式（CDP 驱动 Chrome 自动解验证码）与代理/token 轮换。另附可选 FastAPI 服务器，暴露 OpenAI 与 Anthropic 兼容端点，供 Claude Code 等现有工具接入。README 声明仅用于教育与研究目的，非官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/流式推理/工具调用/图像视频生成/TTS 多能力客户端
- 匿名可用，可选 OAuth 设备流登录与多账号 token 轮换
- 内置 WAF 对抗：bx-ua 签名、浏览器模式自动解验证码、代理轮换
- 可选 FastAPI 服务器暴露 OpenAI 与 Anthropic 兼容端点

## 适用场景

- 在 Python 中以异步方式调用 chat.qwen.ai 的对话与生成能力
- 让 Claude Code 等现有工具通过兼容 API 使用 Qwen 模型
- 需要多轮对话记忆与流式思维链输出的应用开发

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Reverse-engineered async Python client for chat.qwen.ai — text chat, streaming with real-time reasoning, tool calli
> L53: - **Optional FastAPI server** — OpenAI-compatible `/v1/chat/completions` and `/v1/models` (see `server/`)

## 星数曲线

```mermaid
xychart-beta
    title "AnonymoDGH/Qwen-Reverse 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-03 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3e46f8081968` · [字段定义](../../DATASET.md)*
