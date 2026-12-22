# Unmortan-Ellary/Vascura-FRONT

⭐ 23 · HTML · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Unmortan-Ellary/Vascura-FRONT) · [官网](https://unmortan-ellary.github.io/Vascura-FRONT/) · 个人维护

**单 HTML 文件的便携 LLM 聊天前端，含 Lorebook 与宏引擎**

以单个约 500KB HTML 文件运行的浏览器端 LLM 前端，无需 Python/Node.js 下载。连接任意 OpenAI 兼容 API 后端（默认预配置 LM Studio），提供即点即编的文本编辑、9 个 Web 搜索 agent（经 allOrigins 抓取，结果控制在 4K 上下文内）、基于标签触发的 Lorebook 动态注入、内置宏脚本语言（时间/随机/VAR 变量/条件逻辑/LLM 子请求链），以及按 USER 消息保存变量快照的 VAR 系统。附 Character Card 检查/转换工具，Apache 2.0 许可。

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

- 单个约 500KB HTML 文件，浏览器直接运行，无依赖安装
- 9 个 Web 搜索 agent，适配 4K 上下文窗口
- Lorebook 按标签触发注入文本/图片，Macro Engine 支持嵌套与 LLM 子请求
- VAR 快照系统：每条 USER 消息保存变量状态，可回溯重生成

## 适用场景

- 搭配 LM Studio/Llama.CPP 等本地后端进行角色扮演聊天
- 用 Lorebook 与 VAR 变量构建带状态 RPG 对话系统
- 需要便携、免安装的 LLM 网页前端
- 转换 Chub.AI 等平台的 Character Card 供本前端使用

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
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-23 23 → 2026-12-22 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f12cbfc4d3ac` · [字段定义](../../DATASET.md)*
