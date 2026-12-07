# agent-labs-dev/fastbrowse

⭐ 236 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · 组织维护

**给 agent 一个浏览器：网页操作代理，答案逐句引用页面原文**

一个浏览器代理：将页面索引为编号控件，由 LLM 从中选择动作执行，无需维护选择器；回答中的每个论断都附页面逐字引用与定位链接，支持传入 schema 返回校验后的数据。安全机制由代码控制：提交/支付/删除等不可逆动作需 --authorize 授权，密钥仅按声明域名输入且模型只见名称，并有步数、时长、金额限额。通过 fastbrowse 扩展驱动用户已登录的 Chrome，也可用 Browser Use Cloud。提供 CLI、Python 库、Node/Go SDK、MCP server，支持本地模型端点。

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

- 页面控件索引化，LLM 按编号选择动作，无需选择器
- 每个回答论断附带页面逐字引用与跳转链接
- 不可逆动作需 --authorize，密钥按域名输入且模型不可见
- 支持 Ollama/LM Studio/vLLM 等本地端点，无需 API key

## 适用场景

- 让 agent 在我已登录的 Chrome 里完成下单、查价等网页任务
- 批量抓取列表页并返回带引用出处的结构化数据
- 内网环境下用本地模型运行浏览器代理，数据不出网

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A browser agent that picks from the controls a page has, cites the page for every claim, and keeps
> L15: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L54: fastbrowse is MIT-licensed open source software. Choose whether to run the agent yourself or call the managed API:

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-25", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 109 --> 247
    line [120, 216, 221, 222, 223, 225, 229, 230, 231, 232, 234, 235, 236, 236]
```

2026-11-07 120 → 2026-12-07 236（+116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0768bf9a36e8` · [字段定义](../../DATASET.md)*
