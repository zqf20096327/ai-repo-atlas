# CallSohail/openwebu-work

⭐ 44 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/CallSohail/openwebu-work) · [官网](https://openwebui.com/u/callsohail_) · 个人维护

**给 Open WebUI 用户的 15 个插件：增强界面与工作流**

为 Open WebUI 服务器部署构建的 15 个扩展，源于一所大学的实际部署。每个扩展是单个 Python 文件，粘贴进 Open WebUI 的 Tools 或 Functions 面板即可启用，密钥等配置写入 Valves。扩展覆盖四类挂载点：Filters 修改请求与流式回答、Tools 供模型调用（含 Generative UI 与 RAGFlow 检索）、Actions 在回答下加按钮、Event functions 借 Shared Assets Protocol 发布浏览器脚本。部分扩展有 Open WebUI 版本最低要求，浏览器端扩展依赖 /static/loader.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个单文件扩展，含架构图、changelog 与测试
- Generative UI：模型写 JSON spec，Tool 校验并渲染交互卡片，无 CDN 依赖
- RAGFlow 连接器支持多数据集检索与知识图谱，API key 留在服务端
- Mods 允许用户描述功能，模型生成代码经沙箱测试后安装

## 适用场景

- 为机构部署的 Open WebUI 添加文件管理、画廊等界面功能
- 在聊天中接入 RAGFlow 知识库检索
- 让模型以交互卡片形式输出图表与检查清单
- 通过自然语言为 Open WebUI 定制小功能

## 场景标签

`RAG` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Fifteen extensions for Open WebUI, built for a university deployment and written so anyone can install them. Some ch
> L19: Open WebUI gives plugins four places to run, and this repository uses all of them.

## 星数曲线

```mermaid
xychart-beta
    title "CallSohail/openwebu-work 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 36 --> 45
    line [37, 38, 39, 40, 41, 42, 43, 44, 44]
```

2026-11-25 37 → 2026-12-24 44（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `51bec1dac6e6` · [字段定义](../../DATASET.md)*
