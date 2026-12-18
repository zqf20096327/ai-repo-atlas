# agent-labs-dev/fastbrowse

⭐ 239 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**给 agent 一个浏览器：执行网页任务，每条结论附页面引文**

一个浏览器 agent：将页面索引为可执行控件并由编号呈现给 LLM 选择动作，无法点击页面上不存在的元素；完整回答中每条声明附页面原文引文与可跳转链接，可传 schema 返回校验后的数据。提交、支付、删除等不可逆动作默认由代码拦截，密钥仅按声明来源输入、模型只见其名。提供 CLI、Python 库、Node/Go SDK、MCP server 与扩展，可自托管或调用托管 API。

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
- 每条回答声明附页面原文引文与定位链接
- 代码级门控不可逆动作与密钥来源限制
- CLI/Python/Node/Go SDK/MCP 多接口，本地或云端浏览器均可运行

## 适用场景

- 让 agent 在我已登录的 Chrome 里完成下单、填表等网页任务
- 抓取页面信息并要求返回带引文可核验的答案
- 内网自托管模型跑浏览器任务，数据不出内网

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: A browser agent that picks from the controls a page has, cites the page for every claim, and keeps
> L15: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L22: - **Answers you can check.** Every claim in a complete answer cites a verbatim quote from the page, with a link

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-18"]
    y-axis "stars" 230 --> 239
    line [231, 232, 234, 235, 236, 237, 238, 238]
```

2026-11-19 231 → 2026-12-18 238（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bb45a3904d2b` · [字段定义](../../DATASET.md)*
