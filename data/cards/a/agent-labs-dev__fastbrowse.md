# agent-labs-dev/fastbrowse

⭐ 238 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**给 Agent 一个浏览器的浏览器代理：逐条引用页面原文作答**

fastbrowse 是一个 MIT 许可的浏览器代理工具：把页面索引为可操作控件，由 LLM 按编号指名动作执行；回答中的每条声明引用页面原文并可滚动定位。提交、支付、删除等不可逆操作默认被代码拦截，密钥仅在对应 origin 上输入且模型只见名称。提供 CLI、Python 库、Node/Go SDK、MCP server 与编码代理技能，可驱动本地已登录 Chrome、扩展或 Browser Use Cloud；另提供 fastbrowse Cloud 托管 API 与 Electron 桌面应用。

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

- 页面控件索引化，LLM 只能选择页面上存在的动作
- 回答中每条声明附带页面原文引用与定位链接
- 不可逆操作、密钥与花费限额由代码门控
- 支持 CLI/Python/Node/Go SDK/MCP 多种接口与本地模型端点

## 适用场景

- 用自然语言让代理在你的已登录 Chrome 中完成网页任务
- 需要答案可逐条溯源到页面原文的网页信息提取
- 在本地/内网模型上运行浏览器代理以保持数据不出网
- 通过 MCP server 或 SDK 把浏览器能力接入编码代理

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Give your agent a browser.**
> L15: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L28: - **One agent, every interface.** A CLI, a Python library, Node and Go SDKs that need no Python, an MCP

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-11-17", "2026-11-21", "2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-16"]
    y-axis "stars" 230 --> 239
    line [231, 232, 234, 235, 236, 237, 238, 238]
```

2026-11-17 231 → 2026-12-16 238（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `f250e363f6f7` · [字段定义](../../DATASET.md)*
