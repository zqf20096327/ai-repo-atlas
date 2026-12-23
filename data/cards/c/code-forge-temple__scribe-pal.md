# code-forge-temple/scribe-pal

⭐ 22 · TypeScript · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/code-forge-temple/scribe-pal) · 个人维护

**面向浏览器的本地 Ollama AI 聊天侧边栏扩展**

开源浏览器扩展，在浏览网页时提供 AI 聊天界面：通过连接本地或局域网内的 Ollama 服务生成回答，所有 AI 处理与消息在本地网络内完成。功能包括可拖拽聊天框、模型管理（选择/刷新/下载/删除）、每模型独立设置（Thinking、Temperature、Context size）、推理过程实时展示面板、上下文用量环形指示器、文本与图像捕获、文件附件、提示词自定义，以及通过 `/` 命令调用 Agentic Signal 工作流。支持所有 Chromium 与 Gecko 内核浏览器，可从浏览器商店安装或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对接本地/局域网 Ollama 服务，数据处理留在本地网络
- 模型管理：选择、刷新、下载、删除，并支持每模型独立设置
- 推理流实时展示面板与基于 Ollama 精确 token 计数的上下文用量指示器
- 页面文本/图像捕获（@captured-text、@captured-image）与任意类型文件附件

## 适用场景

- 浏览网页时向本地 LLM 提问并讨论当前页面内容
- 在局域网内自托管 Ollama 服务供多台设备上的浏览器使用
- 阅读模型推理过程并跟踪对话上下文窗口占用

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: ScribePal is an Open Source intelligent browser extension that leverages AI to empower your web experience by provid
> L21: - **AI-powered assistance:** Communicates with an AI service (using ollama) to generate responses.
> L22: - **It is PRIVATE:** Because it communicates with a local (within your LAN) Ollama service and LLMs, all your infor

## 星数曲线

```mermaid
xychart-beta
    title "code-forge-temple/scribe-pal 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-24 22 → 2026-12-23 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5fa6d6ce0b28` · [字段定义](../../DATASET.md)*
