# andrewmlu/parachute

⭐ 24 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/andrewmlu/parachute) · 个人维护

**供 agent 调用的浏览器任务 CLI：给定目标后在 Chrome 后台完成操作**

一个 Python 编写的 CLI 工具：用户给出目标与起始页面，它在用户自己的 Chrome 调试端口上以后台标签页执行任务，按页调用一次模型、以页面文本为主读取内容，返回含状态、答案、URL、截图与成本的 JSON 结果。支持 basic/standard/fast/unlimited 四种模式、只读默认安全策略（不输入密码与卡号）、后台运行与中途改指令，并将每次运行的页面存档为截图与文本以供回放成 GIF/WebP/MP4。需要 Python 3.11+、Chrome/Chromium 与模型登录或 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 给定目标与起始页，在 Chrome 后台标签页执行并返回 JSON 结果
- 模型接入方式包括 Codex 的 ChatGPT 登录（免 API key）、OpenAI API、OpenRouter 及任意 Chat Completions 服务器
- 默认只读：购买、支付、发帖等操作需 --approve/--gate/--no-read-only 批准
- 页面存档与 replay 命令可将运行回放为 GIF/WebP/MP4

## 适用场景

- 让 Claude Code、Codex 等 agent 以一条 shell 命令完成浏览器任务
- 维基百科路径、表单填写、商品查询等网页操作自动化
- 批量抓取分页列表并保存为 JSON lines 文件

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Give Parachute a goal and a start page. It does the task in a background tab of your Chrome with the model you choo
> L84: 5. Hand it to your agent. Any agent that can run a shell command can use Parachute, including Claude Code, Codex an
> L97: - **Your choice of model:** a ChatGPT sign-in through Codex with no API key, the OpenAI API, OpenRouter, or any Cha

## 星数曲线

```mermaid
xychart-beta
    title "andrewmlu/parachute 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 21 --> 26
    line [22, 25, 24, 24]
```

2026-12-19 22 → 2026-12-26 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `39b315059303` · [字段定义](../../DATASET.md)*
