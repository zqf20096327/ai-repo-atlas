# AmirMotefaker/Create-your-own-ChatGPT

⭐ 23 · Jupyter Notebook · 推送 2026-12-09 · [GitHub](https://github.com/AmirMotefaker/Create-your-own-ChatGPT) · 个人维护

**用 Python 调用 OpenAI API 构建自己的 CLI 聊天工具**

该项目提供基于官方 OpenAI Python SDK 的命令行聊天程序 chat.py，通过 Responses API 生成回答，支持多轮会话（previous_response_id 维持状态）、默认模型 gpt-5.5 且可用 OPENAI_MODEL 或 --model 覆盖；另保留两份 2023 年代的 Jupyter 教程笔记本作为历史档案，README 提示其中可能含已弃用 API 用法。附离线单元测试与 GitHub Actions CI（Python 3.10/3.12），CI 会检查意外提交的 API key 并阻止旧式调用进入现代入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于官方 OpenAI SDK 的 CLI 单轮/多轮聊天入口 chat.py
- previous_response_id 维持多轮会话状态，模型可用 --model 切换
- 保留两份历史 Jupyter 教程笔记本作为教学档案
- 离线单元测试与 CI 校验，含 API key 泄漏检测

## 适用场景

- 在终端用一条命令向 OpenAI 模型提问
- 学习 Responses API 的多轮会话实现方式
- 查阅 2023 年代 Python 调用 ChatGPT 的教程笔记本

## 场景标签

`聊天机器人` `教程课程` · 领域:对话与助手

## 证据(README 行号)

> L7: A modern OpenAI Responses API CLI plus the orignal historical Jupyter notebooks that documented the project's early 
> L11: The supported entry point is `chat.py`, backed by `openai_service.py`.

## 星数曲线

```mermaid
xychart-beta
    title "AmirMotefaker/Create-your-own-ChatGPT 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-05", "2026-12-21"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-21 22 → 2026-12-21 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1c3becadd0ec` · [字段定义](../../DATASET.md)*
