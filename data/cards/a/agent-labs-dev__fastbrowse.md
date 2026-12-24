# agent-labs-dev/fastbrowse

⭐ 240 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**给开发者的浏览器 agent：LLM 按页面控件操作并逐句引用出处**

fastbrowse 是一个浏览器自动化 agent：将页面索引为带编号的控件列表，由驱动 LLM 按编号选择动作执行任务，无需维护选择器；完成答案中每个声明引用页面原文并附跳转链接。提交、支付、删除等不可逆动作由代码门控（--authorize），密钥只按声明 origin 输入且模型仅见名称。双模型架构：驱动 LLM 加判定代码门控问题的决策模型（默认 Jev），两者均可换为本地模型。提供 CLI、Python 库、Node/Go SDK、MCP server，可本地自托管或用托管 API。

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

- 页面控件索引驱动，无可维护选择器
- 答案逐句引用页面原文并附跳转链接
- 不可逆动作与密钥输入由代码门控
- CLI/Python 库/Node/Go SDK/MCP server 多接口

## 适用场景

- 用一句自然语言驱动浏览器完成查询并获得带出处的答案
- 在授权控制下自动化含登录、下单等步骤的网页流程
- 通过 MCP server 或 skill 把浏览器能力接入 coding agent

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A browser agent that picks from the controls a page has, cites the page for every claim, and keeps
> L15: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L31: - **One agent, every interface.** A CLI, a Python library, Node and Go SDKs that need no Python, an MCP

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 233 --> 241
    line [234, 235, 236, 237, 238, 239, 240, 240]
```

2026-11-25 234 → 2026-12-24 240（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `581539feeef5` · [字段定义](../../DATASET.md)*
