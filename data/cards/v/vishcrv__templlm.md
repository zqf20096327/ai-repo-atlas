# vishcrv/templlm

⭐ 18 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/vishcrv/templlm) · [官网](https://www.npmjs.com/package/templlm) · 个人维护

**把已登录的 ChatGPT/Claude 网页转为本地 REST API，免 API key**

在本地运行的一个小型服务器：用 Playwright 驱动一个保持登录态的 Chrome 窗口，把 chatgpt.com 与 claude.ai 的聊天页面封装成 HTTP 端点，返回 JSON 或 SSE 流。支持命名会话跨重启延续对话、通过 HTTP 管理账号聊天记录、从站点内部响应读取配额用量。仅监听 127.0.0.1 且无 CORS。README 明确声明未获 OpenAI/Anthropic 背书，要求使用者遵守站点服务条款，生产/商业用途应使用官方 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将已登录浏览器会话转为 /chatgpt/ask 与 /claude/ask 端点，无需 API key
- 支持 JSON 与 SSE 流式响应，两站点可并行请求
- 命名会话跨重启保持对话，聊天记录可通过 HTTP 列举/搜索/改名/删除
- 从站点自身响应读取账户配额（Claude 5 小时/周窗口、ChatGPT 各功能配额）

## 适用场景

- 在脚本、cron 任务里调用已登录账号的 ChatGPT/Claude，不走计费 API
- 为个人工具接入 LLM 回答并保留每个应用的独立会话
- 在终端直接向 ChatGPT 或 Claude 提问并得到 markdown 输出

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  templlm turns the ChatGPT and Claude tabs you're already logged into into HTTP endpoints on <code>localhost</code>.
> L33: A small server on your machine. It keeps a Chrome window (where you're logged in to chatgpt.com and claude.ai) in t
> L29: > templlm automates the regular chatgpt.com and claude.ai web apps with Playwright. It's meant for education, exper

## 星数曲线

```mermaid
xychart-beta
    title "vishcrv/templlm 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b60786613fde` · [字段定义](../../DATASET.md)*
