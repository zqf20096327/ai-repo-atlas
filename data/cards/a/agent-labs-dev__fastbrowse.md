# agent-labs-dev/fastbrowse

⭐ 239 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · [官网](fastbrowse.ai) · 组织维护

**给 agent 接入浏览器的工具：逐动作决策、答案逐条引用页面原文**

以 CLI、Python 库、Node/Go SDK、MCP server 形式提供的浏览器 agent：每页索引为编号控件列表交由 LLM 选取动作，无需维护选择器；答案中每条声明附页面逐字引用与可跳转链接。代码层管控不可逆动作、凭据与花费上限（步骤/时间/金额），密钥仅在声明的 origin 上输入。默认经 OpenRouter 调用模型，也可指向 Ollama/LM Studio/vLLM 等本地端点免 API key 运行；另提供托管版 fastbrowse Cloud（付费 API，含免费额度）。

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

- 页面控件编号索引 + LLM 命名动作，无法点击页面上不存在的元素
- 答案每条声明附页面逐字引用与锚点链接，支持 schema 校验输出
- 代码强制门控：提交/支付/删除/发送需 --authorize，秘密仅按 origin 输入且模型只见名称
- 同一 agent 提供 CLI、Python/Node/Go SDK、MCP server 与编码 agent 技能

## 适用场景

- 让 agent 在我登录的 Chrome 里完成签到、加购、结账等网页任务
- 抓取页面信息并要求每条结论都能回溯到原文引用
- 本地部署模型跑 agent，页面数据不出内网

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A browser agent that picks from the controls a page has, cites the page for every claim, and keeps
> L15: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L22: - **Answers you can check.** Every claim in a complete answer cites a verbatim quote from the page, with a link

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-15", "2026-12-19", "2026-12-21"]
    y-axis "stars" 231 --> 240
    line [232, 234, 235, 236, 237, 238, 239, 239]
```

2026-11-22 232 → 2026-12-21 239（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `81e72012c0ca` · [字段定义](../../DATASET.md)*
