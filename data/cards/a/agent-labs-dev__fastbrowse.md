# agent-labs-dev/fastbrowse

⭐ 240 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**浏览器 agent CLI/SDK：驱动真实 Chrome 完成网页任务并逐句引用页面出处**

以 CLI、Python 库与 Node/Go SDK 形式提供的浏览器 agent：将页面索引为编号控件清单交由 LLM 选择动作，无需维护选择器；完成的答案中每条声明附页面原文引用与跳转链接。提交、支付、删除等不可逆操作默认被代码拦截，需 --authorize 放行；密钥仅按声明的 origin 输入且模型只见名称。驱动与决策两个模型均可自选，支持云端托管 API（fastbrowse Cloud）或本地自托管运行。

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

- 页面控件索引驱动动作，答案逐句附页面引用
- 不可逆操作、密钥与花费上限由代码管控
- 驱动/决策模型可分离配置，支持 Ollama/vLLM 等本地端点
- CLI、Python、Node/Go SDK、MCP server 多种接口

## 适用场景

- 让 agent 在我已登录的 Chrome 里完成搜索、下单等网页任务
- 抓取页面数据并要求每条结论都能跳回原文核验
- 在内网本地模型上运行浏览器自动化，页面数据不出网

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L19: - **Your models.** Both are yours to pick: any LLM from a hosted provider, a local server or any OpenAI-compatible
> L31: - **One agent, every interface.** A CLI, a Python library, Node and Go SDKs that need no Python, an MCP

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-19", "2026-12-23"]
    y-axis "stars" 231 --> 241
    line [232, 234, 235, 236, 237, 238, 239, 240]
```

2026-11-24 232 → 2026-12-23 240（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7c9725c67014` · [字段定义](../../DATASET.md)*
