# andrewmlu/parachute

⭐ 25 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/andrewmlu/parachute) · 个人维护

**给 agent 用的 CLI：在后台 Chrome 标签页完成浏览器任务并返回 JSON**

一个可被其他 agent 以单条 shell 命令调用的浏览器任务执行器：在已运行的 Chrome（调试端口）标签页中读取页面文本，向模型请求计划并随流式响应逐步执行，返回答案、最终 URL、页面截图与关键页清单。提供 run/start/steer/stop/resume 等命令、多种成本/速度模式、只读默认防护与运行回放生成 GIF/MP4。需 Python 3.11+ 和 Chrome/Chromium，通过 Codex 登录、OpenAI、OpenRouter 或任意 Chat Completions 服务器调用模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 可单命令调用，返回含 answer/final_url/key_pages 的 JSON 结果
- 四种模式（basic/standard/fast/unlimited）在成本与速度间权衡
- 默认只读：拒绝购买、删除、登录等标签的点击，密码不进入模型
- 运行回放将保存的截图与时间戳生成 GIF/WebP/MP4

## 适用场景

- 让 Claude Code/Codex 等 agent 把浏览器多步操作交给一条命令完成
- 在几个页面间查资料、读页面数值、填多步表单
- 多任务并行无人值守执行并限定成本与步数上限

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: Powerful agentic retrieval and capture harness for ultra-fast task execution. Parachute does a browser task in a bac
> L166: Any agent that can run a shell command can use Parachute: Claude Code, Codex, Hermes Agent. For Hermes, copy `inte

## 星数曲线

```mermaid
xychart-beta
    title "andrewmlu/parachute 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 21 --> 26
    line [22, 25]
```

2026-12-19 22 → 2026-12-20 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `047925a86c5f` · [字段定义](../../DATASET.md)*
