# 0rand/MediaLLMProxy

⭐ 10 · C# · MIT · 推送 2026-12-09 · [GitHub](https://github.com/0rand/MediaLLMProxy) · 个人维护

**本地代理：让纯文本 LLM 处理图像/音频输入**

一个零依赖的 OpenAI 兼容本地代理，检测聊天请求中的图像/音频部分，转发到本地视觉模型或 STT，将生成的观察文本注入后改写给纯文本模型处理。支持 vLLM、Ollama、llama.cpp、LM Studio 等任何 OpenAI 兼容端点；提供单一模型别名接口、SSE 流式透传、结构化输出兼容策略、工具消息中媒体的重定位（针对 DeepSeek 模板限制）。以 .NET 单二进制发布，构建脚本可自举安装 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测图像/音频部件并绕道本地视觉模型/STT，改写为文本观察
- 兼容 vLLM、Ollama、llama.cpp、LM Studio 等 OpenAI 兼容端点
- 单二进制部署，build.sh 可自举安装 .NET SDK
- 提供 Hermes、opencode 等客户端的接入配置与已知问题说明

## 适用场景

- 让本地纯文本模型能回答带图像的问题
- 统一多个客户端接入同一组本地模型端点
- 绕过 DeepSeek 等后端对 tool 消息中图片的限制

## 场景标签

`多模态` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: MediaLLMProxy is a small, dependency-free OpenAI-compatible proxy that makes
> L11:  requires a cloud. Works with vLLM, oMLX, Ollama, llama.cpp, LM Studio, or any
> L58: So the honest onboarding is: **`git clone` → `./build.sh` → running.**

## 星数曲线

```mermaid
xychart-beta
    title "0rand/MediaLLMProxy 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `555c5d13c7a0` · [字段定义](../../DATASET.md)*
