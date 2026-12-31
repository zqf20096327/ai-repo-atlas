# kartikm7/llocal

⭐ 173 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kartikm7/llocal) · [官网](https://www.llocal.in) · 个人维护

**基于 Ollama 的本地隐私聊天桌面客户端（Windows/Mac/Linux）**

LLocal 是一个 Electron + React + TypeScript 桌面应用，通过 Ollama 在本机运行开源 LLM（Llama3.1、Phi-3、Mistral 等），对话全程本地处理。功能包括本地存储聊天记录、模型切换与拉取、图像上传、网页抓取与 DuckDuckGo 搜索、基于本地向量库的 PDF/PPTX/DOCX/CSV/TXT 文件问答、Markdown 渲染与 5 套主题。当前构建未签名，Windows/Mac 会触发未知发布者提示；Mac 需手动克隆仓库执行 npm 构建或使用 Universal 包绕过验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama 全程本地处理，聊天记录与向量库本地存储
- 本地向量库支持 PDF/PPTX/DOCX/CSV/TXT 文件问答
- 内置网页抓取与 DuckDuckGo 搜索，支持视觉模型图像上传
- 提供 Windows/Mac/Linux 安装包，5 套明暗主题

## 适用场景

- 在无网络的本地环境与开源 LLM 对话
- 对多个本地文档提问并持久化问答记录
- 为视觉模型上传图片进行对话

## 场景标签

`聊天机器人` `文档问答` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Aiming to provide a seamless and privacy driven chatting experience with open-sourced technologies(Ollama), particul
> L13: - Llocal utilizes Ollama which ensures that from processing to utilizing everything happens on your machine LLocall
> L55: LLocal is an Electron application with React and TypeScript.

## 星数曲线

```mermaid
xychart-beta
    title "kartikm7/llocal 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 171 --> 174
    line [172, 173, 173]
```

2026-12-26 172 → 2026-12-31 173（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8efc925f03fd` · [字段定义](../../DATASET.md)*
