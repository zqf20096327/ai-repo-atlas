# agent-labs-dev/fastbrowse

⭐ 240 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**浏览器自动化 agent：页面控件驱动操作，回答逐条引用页面原文**

一个浏览器 agent 工具：将页面索引为编号控件，由 LLM 从中选定操作，回答中的每个声明附页面原文引用与跳转链接。提交/支付/删除等不可逆操作需代码门控授权，密钥仅按域名输入且模型只见其名称，支持步数/时间/金额上限。提供 CLI、Python 库、Node/Go SDK、MCP 服务器，可运行在用户已登录的 Chrome（经扩展）或 Browser Use Cloud 浏览器；本地路径自带模型 key，另有 fastbrowse Cloud 托管 API（免费额度 $2/月）。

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

- 页面控件索引驱动操作，无需维护选择器
- 回答中每个声明引用页面原文并附跳转链接
- 代码门控不可逆操作，密钥按域名输入且对模型不可见
- CLI/Python/Node/Go SDK/MCP 服务器多种接口

## 适用场景

- 让 agent 在我已登录的 Chrome 里完成下单、签到等网页任务
- 抓取页面信息并要求每条结论都有原文出处
- 在本地/内网模型上跑浏览器任务，数据不出内网

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A browser agent that picks from the controls a page has, cites the page for every claim, and keeps
> L16: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L33: - **One agent, every interface.** A CLI, a Python library, Node and Go SDKs that need no Python, an MCP

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-26"]
    y-axis "stars" 233 --> 241
    line [234, 235, 236, 237, 238, 239, 240, 240]
```

2026-11-27 234 → 2026-12-26 240（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6ae0c970a94a` · [字段定义](../../DATASET.md)*
