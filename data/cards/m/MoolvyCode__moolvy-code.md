# MoolvyCode/moolvy-code

⭐ 4 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/MoolvyCode/moolvy-code) · 个人维护

**本地 LLM 的终端风格桌面聊天客户端**

基于 Electron + TypeScript + React 的桌面聊天界面，面向本地运行的大语言模型。默认连接 localhost，任何提供 /v1/chat/completions 的服务端均可接入，自动检测模型列表与上下文窗口大小。支持图片附件发送给视觉模型、文件代码 diff 卡片与 /diff 对比命令、KaTeX 公式渲染、代码窗口与流式输出。数据不经云端，无账号与遥测。提供英文与俄文界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对接 Ollama、LM Studio、llama.cpp、vLLM、LocalAI 等 OpenAI 兼容后端
- 图片附件送视觉模型、文本/代码文件附件与 diff 卡片
- 自动检测模型列表与上下文窗口，含 token 用量与速度显示
- 本地运行：无云端、无账号、无遥测

## 适用场景

- 在本机上与 Ollama/llama.cpp 等本地模型对话
- 让模型修改代码附件并查看行级 diff
- 离线或隐私要求环境下使用 LLM 聊天工具

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: A terminal-style desktop chat for **local LLMs**. Works with Ollama, LM Studio, llama.cpp and any OpenAI-compatible 
> L12: - **Any backend.** Ollama, LM Studio, llama.cpp, vLLM, LocalAI… anything with `/v1/chat/completions`. Model list an

## 星数曲线

```mermaid
xychart-beta
    title "MoolvyCode/moolvy-code 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fe127b243099` · [字段定义](../../DATASET.md)*
