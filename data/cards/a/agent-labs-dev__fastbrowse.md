# agent-labs-dev/fastbrowse

⭐ 240 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**给 Agent 接浏览器的工具：LLM 驱动页面操作并逐句引用出处**

fastbrowse 是一个 MIT 许可的开源浏览器 Agent：把页面索引成控件清单交给 LLM 按编号选择动作，答案中每个声明附页面原文引用与跳转链接；提交/支付/删除等不可逆动作、密钥输入与花费上限由代码闸门控制，决策模型（默认 Jev）判定闸门问题。提供 CLI、Python 库、Node/Go SDK、MCP server 与编码 Agent 技能，可接入托管模型、本地服务器或任意 OpenAI 兼容端点，也可改用 fastbrowse Cloud 托管 API。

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

- 页面控件索引驱动动作选择，无需维护选择器
- 答案中每个声明附页面逐字引用与可跳转链接
- 不可逆动作、密钥按 origin 输入、步数/时间/金额上限由代码强制执行
- CLI/Python/Node SDK/Go SDK/MCP server 多接口，支持本地模型双角色

## 适用场景

- 用自然语言让 Agent 在真实浏览器中完成网页任务
- 需要答案可回溯到页面原文的网页信息抽取
- 在自己登录态的 Chrome 中执行购物/表单等操作
- 将浏览器能力接入编码 Agent 或 MCP 客户端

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
    x-axis ["2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 233 --> 241
    line [234, 235, 236, 237, 238, 239, 240, 240]
```

2026-11-25 234 → 2026-12-24 240（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `112005277d31` · [字段定义](../../DATASET.md)*
