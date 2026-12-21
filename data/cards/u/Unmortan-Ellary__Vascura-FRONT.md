# Unmortan-Ellary/Vascura-FRONT

⭐ 23 · HTML · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/Unmortan-Ellary/Vascura-FRONT) · 个人维护

**单 HTML 文件的 LLM 聊天前端，无需安装依赖**

一个约 500KB 的单文件 HTML 聊天前端，在浏览器中打开即用，无 Python/Node.js 依赖。通过 OpenAI 兼容 API 连接各类后端（LM Studio、KoboldCpp、Llama.cpp Server、Oobabooga 等），提供 Lorebook 动态注入、内置宏脚本语言、9 个 Web 搜索 Agent、Token 预测补全、VAR 变量快照、LLM 主动发起对话等机制，面向角色扮演与本地 LLM 使用者。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 HTML，浏览器直接运行，无安装依赖
- Lorebook 动态注入文本与图片，宏脚本支持嵌套与逻辑判断
- 9 个 Web 搜索 Agent，结果适配 4K 上下文窗口
- VAR 快照系统：每条消息保存变量状态作为存档点

## 适用场景

- 连接本地 LM Studio 后端进行角色扮演聊天
- 用 Lorebook 和宏引擎构建带变量状态的 RPG 对话
- 让 LLM 自主发起对话或执行分步任务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: - **Dependency-Free:** No downloads, no Python, no Node.js - just a single compact (500~ kb) HTML file that runs in 
> L11: - **OpenAI-compatible API:** The most widely supported standard, chat-completion format.
> L35: 5. **Any OpenAI-API-Compatible Backend:**

## 星数曲线

```mermaid
xychart-beta
    title "Unmortan-Ellary/Vascura-FRONT 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-22 23 → 2026-12-21 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7495040a7360` · [字段定义](../../DATASET.md)*
