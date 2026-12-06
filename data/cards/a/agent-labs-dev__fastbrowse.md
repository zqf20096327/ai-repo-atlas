# agent-labs-dev/fastbrowse

⭐ 236 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · 组织维护

**给 agent 和用户一个可控浏览器：索引页面控件执行任务并逐条引用出处**

fastbrowse 是一个浏览器 agent：将页面索引为编号控件供 LLM 选择动作，由 Jev 决策模型判断安全门控（不可逆操作、密钥、预算），答案中每条声明附页面原文引用与跳转链接。以 CLI、Python 库、Node/Go SDK、MCP server 形式提供；可在用户已登录的 Chrome（经扩展）或 Browser Use Cloud 运行；支持 OpenRouter 云端或 Ollama/vLLM 等本地模型端点。提交/支付等不可逆操作需 --authorize 代码门控放行。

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

- 页面索引为编号控件，LLM 只能选页面上存在的动作，无需维护选择器
- 每条答案声明引用页面原文并附滚动定位链接，支持 schema 校验输出
- 代码级门控：不可逆操作需授权，密钥仅按 origin 输入且模型只见名称
- CLI、Python、Node/Go SDK、MCP server 多接口；支持无云 key 的本地模型运行

## 适用场景

- 让 agent 用我已登录的 Chrome 完成下单、签到等网页任务并核对引用
- 批量翻页抓取列表数据并保留逐条出处
- 在企业内网用本地模型跑浏览器任务，页面数据不出网
- 给编码 agent 提供 MCP server 或 skill 形式的浏览器能力

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A browser agent that picks from the controls a page has, cites the page for every claim, and keeps
> L29: - **One agent, every interface.** A CLI, a Python library, Node and Go SDKs that need no Python, an MCP
> L54: fastbrowse is MIT-licensed open source software. Choose whether to run the agent yourself or call the managed API:

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 14 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-25", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 109 --> 247
    line [120, 216, 221, 222, 223, 225, 229, 230, 231, 232, 234, 235, 236, 236]
```

2026-11-06 120 → 2026-12-06 236（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3fc0f8d6ef48` · [字段定义](../../DATASET.md)*
