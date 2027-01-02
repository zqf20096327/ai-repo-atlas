# bailuo14/StarMory

⭐ 13 · Rust · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/bailuo14/StarMory) · 个人维护 · 中文 README

**面向陪伴/角色扮演用户的本地大模型桌面客户端，跨会话记忆**

基于 Tauri 与 llama.cpp 的 Windows 本地大模型客户端，主打长期记忆系统：记忆星图、跨会话续章、断字回复，面向陪伴型/角色扮演用户，对工具型使用同样生效。首次启动按显卡自动配置推理引擎（CUDA/Vulkan/CPU），支持 GGUF 模型加载、显存估算、MTP 投机解码、视觉理解、MCP 工具、离线语音朗读，并可将内置 llama-server 作为 OpenAI 兼容后端供 SillyTavern 等外部前端调用。解压即用，GPL v3 许可，不附带模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 长期记忆星图与跨会话续章、断字回复机制
- 首次启动按显卡自动匹配 llama.cpp 引擎（CUDA 约 373 MB / Vulkan 约 30 MB / 内置 CPU）
- 内置 llama-server 提供 OpenAI 兼容接口，可作外部前端后端
- 支持 MCP 工具（stdio 与 Streamable HTTP）、离线语音朗读、mmproj 视觉理解

## 适用场景

- 本地离线运行 GGUF 模型进行角色扮演陪伴对话
- 给 SillyTavern（酒馆）等前端当 OpenAI 兼容后端
- 从 LM Studio / Ollama 迁移聊天记录与 MCP 配置
- 多显卡机器上手动指定 CUDA 设备跑本地推理

## 场景标签

`聊天机器人` `Agent 记忆` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L43: 断字回复（像真人一样一条一条发消息）——这是为"陪伴型/角色扮演型"用户做的记忆系统，
> L64: - 基于 llama.cpp，内核可替换为你自己编译的版本

## 星数曲线

```mermaid
xychart-beta
    title "bailuo14/StarMory 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-02 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `1e4ee97731a3` · [字段定义](../../DATASET.md)*
