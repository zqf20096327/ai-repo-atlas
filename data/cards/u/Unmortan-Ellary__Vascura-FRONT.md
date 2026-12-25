# Unmortan-Ellary/Vascura-FRONT

⭐ 23 · HTML · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Unmortan-Ellary/Vascura-FRONT) · [官网](https://unmortan-ellary.github.io/Vascura-FRONT/) · 个人维护

**单文件浏览器端 LLM 聊天前端，面向本地/兼容 API 用户**

以单个约 500KB HTML 文件运行的 LLM 前端，无需 Python/Node.js 或下载依赖，浏览器中直接打开使用。面向使用 OpenAI 兼容后端（如 LM Studio、KoboldCpp、Llama.cpp Server、Text Generation WebUI）的用户。核心机制包括：9 个网页搜索 Agent 将结果注入上下文（限 4K token）、Lorebook 动态注入文本与图片、宏引擎（变量/条件/骰子/子请求）、每条用户消息的 VAR 快照存档、Token 预测建议（Tab 接受）、LLM 主动发起对话定时器。采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 HTML 文件免安装运行，无 Python/Node.js 依赖
- 9 个搜索 Agent 将网页结果作为内部知识注入，适配 4K 上下文
- 宏引擎支持变量快照、条件逻辑、嵌套 LLM 子请求（{{llm}}）
- Lorebook 按标签触发注入文本/图片/宏脚本

## 适用场景

- 连接本地 LM Studio/Llama.cpp 后端进行角色扮演聊天
- 用 Lorebook 与宏引擎构建带状态变量的 RPG 对话
- 让 LLM 自主发起对话并自动补全未回复的消息
- 转换 Chub.AI 角色卡（V1-V3）为本前端格式

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: - **Dependency-Free:** No downloads, no Python, no Node.js - just a single compact (500~ kb) HTML file that runs in 
> L35: 5. **Any OpenAI-API-Compatible Backend:**

## 星数曲线

```mermaid
xychart-beta
    title "Unmortan-Ellary/Vascura-FRONT 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-26 23 → 2026-12-25 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3313f6da7ed4` · [字段定义](../../DATASET.md)*
