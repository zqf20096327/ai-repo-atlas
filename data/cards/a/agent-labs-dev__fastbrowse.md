# agent-labs-dev/fastbrowse

⭐ 240 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**浏览器代理：LLM 按页面控件执行任务，回答逐条引用页面**

fastbrowse 是 MIT 许可的开源浏览器代理：把页面索引为控件清单，LLM 按编号选择动作，不能点击页面上不存在的元素，无需维护选择器。运行使用两个模型——驱动 LLM 与决策模型（默认 Jev，判断不可逆点击等门控问题）；代码层控制提交、支付、删除等不可逆操作与密钥输入，强制步骤、时长与金额上限。完成的回答逐条引用页面原文并附可跳转链接。提供 CLI、Python 库、Node/Go SDK、MCP server 与编码代理 skill，模型可全部用本地端点。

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

- 页面控件索引驱动，LLM 只能选择页面上存在的动作
- 回答中每条声明引用页面原文并附跳转链接
- 代码层门控：不可逆操作需授权、密钥按 origin 输入、步骤/时长/金额上限
- CLI、Python、Node/Go SDK、MCP server 多接口

## 适用场景

- 在我的已登录 Chrome 里让代理完成网页操作任务
- 需要每条结论可溯源到页面原文的网页问答
- 用本地模型在内部网络运行浏览器自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L23: - **Answers you can check.** Every claim in a complete answer cites a verbatim quote from the page, with a link
> L33: - **One agent, every interface.** A CLI, a Python library, Node and Go SDKs that need no Python, an MCP

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-29"]
    y-axis "stars" 233 --> 241
    line [234, 235, 236, 237, 238, 239, 240, 240]
```

2026-11-30 234 → 2026-12-29 240（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `08e3443ddbb1` · [字段定义](../../DATASET.md)*
