# agent-labs-dev/fastbrowse

⭐ 240 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**浏览器 agent 库/CLI：LLM 驱动操作页面并逐句引用出处**

fastbrowse 提供 CLI、Python 库、Node/Go SDK、MCP 服务器与编码 agent 技能等多种接口，让 LLM 在真实浏览器中执行用户描述的任务并返回带引用的回答。机制上：页面被索引为编号控件供 LLM 选择动作，无需维护选择器；每个回答中的声明须引用页面原文并附跳转链接；提交、支付、删除等不可逆操作由代码门控，密钥按 origin 绑定，模型只看到名称。需 uv、Python 3.13+ 与 Chrome 扩展，默认经 OpenRouter 计费，也可配本地模型免 API key 运行。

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

- 页面索引为编号控件，LLM 按号选动作，无选择器可维护
- 回答中每条声明引用页面原文并附可跳转链接
- 代码门控不可逆操作与消费限额（步数/时间/美元）
- 支持 OpenRouter、OpenAI、Anthropic 及 Ollama、vLLM 等本地端点

## 适用场景

- 让 agent 在自己登录的 Chrome 中完成网页任务并核对引用
- 用本地模型跑浏览器自动化，数据不出内网
- 传 schema 让网页数据返回为校验过的结构化结果
- 作为 MCP 服务器或 SDK 嵌入应用与编码 agent

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A browser agent that picks from the controls a page has, cites the page for every claim, and keeps
> L16: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L86: uvx fastbrowse "What is the title of the top story right now?" --start https://news.ycombinator.com/

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-30"]
    y-axis "stars" 233 --> 241
    line [234, 235, 236, 237, 238, 239, 240, 240]
```

2026-12-01 234 → 2026-12-30 240（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4e0778b48af9` · [字段定义](../../DATASET.md)*
