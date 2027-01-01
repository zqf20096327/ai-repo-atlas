# agent-labs-dev/fastbrowse

⭐ 239 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**浏览器 agent：LLM 驱动页面操作，答案逐句引用页面原文**

fastbrowse 提供 CLI、Python 库、Node/Go SDK、MCP 服务器与浏览器扩展，用 LLM 在页面已有控件中按编号选择动作完成浏览器任务。机制包括页面控件索引、每条回答附带页面原文引用与跳转链接、代码层限制提交/支付/删除等不可逆动作与花费上限。需要 uv 与 Chrome 扩展，模型可接 OpenRouter 托管端点或本地 Ollama/LM Studio/vLLM，另提供 fastbrowse Cloud 托管 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 页面控件编号索引，LLM 只能选择页面上存在的动作
- 回答中每条声明引用页面原文并可滚动定位
- 代码层门控不可逆动作、密钥按 origin 输入、步数/时间/美元限额
- CLI、Python/Node/Go SDK、MCP 服务器与 coding agent skill 多种接口

## 适用场景

- 让 agent 在我已登录的 Chrome 里完成下单、表单等网页任务
- 抓取网页信息并要求每条结论都有页面出处
- 用本地模型跑浏览器自动化，数据不出内网

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L34: - **One agent, every interface.** A CLI, a Python library, Node and Go SDKs that need no Python, an MCP
> L120: A run uses two models, and you pick each one:
> L122: - **The LLM driver** picks actions and composes answers. `FASTBROWSE_LLM_PROVIDER` selects OpenRouter (the default

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-19", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 234 --> 241
    line [235, 236, 237, 238, 239, 240, 239, 239]
```

2026-12-03 235 → 2027-01-01 239（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `88a2549ab235` · [字段定义](../../DATASET.md)*
