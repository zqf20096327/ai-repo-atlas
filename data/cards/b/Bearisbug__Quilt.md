# Bearisbug/Quilt

⭐ 105 · TypeScript · Apache-2.0 · 推送 2026-11-04 · [GitHub](https://github.com/Bearisbug/Quilt) · 个人维护 · 中文 README

**本地运行的设计工具：一句话生成多屏 HTML 原型并支持 agent 读写画布**

Quilt 是一个在本地单进程运行的设计工具，无账号、无云后端，数据存储于 ~/.quilt。用户用一句话描述应用，工具规划 4–6 屏主流程并逐屏生成自包含 HTML，排布到无限画布上，支持点击原型、元素级编辑、设计系统令牌、共享组件、版本历史与局域网多人协作。生成通道可选 claude CLI、Anthropic/Gemini API key 或 OpenAI 兼容端点。通过 MCP 在 127.0.0.1:3100/mcp 暴露 57 个工具和 7 个资源，供本地编码 agent 读写画布；也可将任务交给运行中的 Claude Code 会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话生成 4–6 屏 HTML 设计并布局到无限画布，每屏最多 4 个候选
- MCP 双向集成：57 个工具、7 个资源，编码 agent 可读写画布
- 原型支持屏幕间跳转、状态保持与离线 HTML 导出
- 本地单进程运行，数据存于 ~/.quilt，支持中英文界面

## 适用场景

- 把一句话需求快速变成可点击的多屏原型
- 让本地编码 agent 通过 MCP 读取设计并参与生成/修改
- 在画布上维护设计系统令牌并同步所有屏幕
- 局域网内多人共同查看和编辑同一项目

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  AI-native infinite-canvas design tool.
> L28: - **Generate.** Describe the app. Quilt plans a 4–6 screen main flow (or the 1–4 screens you ask for), generates ea
> L38: - **MCP, both ways.** Your coding agent gets 57 tools and 7 resources at `http://127.0.0.1:3100/mcp`. Quilt can als

## 星数曲线

```mermaid
xychart-beta
    title "Bearisbug/Quilt 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-27", "2026-12-01"]
    y-axis "stars" 103 --> 107
    line [104, 105, 104, 105, 106, 105, 105]
```

2026-10-29 104 → 2026-12-01 105（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `39ae7bbd3bd9` · [字段定义](../../DATASET.md)*
