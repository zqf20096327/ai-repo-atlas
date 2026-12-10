# agent-labs-dev/fastbrowse

⭐ 237 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/agent-labs-dev/fastbrowse) · 组织维护

**给 agent 接入浏览器的 Python 工具：页面控件索引驱动、回答逐条引用原文**

一个浏览器 agent：将页面索引为编号控件，由 LLM 从中点名要执行的动作，配 Jev 决策模型判断代码门控问题（如操作是否不可逆）；完整回答中每条声明都附页面原文引用与跳转链接，可传入 schema 返回校验后的数据。提交/支付/删除/发送等不可逆操作默认由代码拦截，密钥仅按声明的 origin 输入且模型只见名称。提供 CLI、Python 库、Node/Go SDK、MCP server，可用自有模型密钥或本地端点运行，另有 fastbrowse Cloud 托管 API。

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

- 页面索引为编号控件，LLM 从中选择动作，无选择器需维护
- 回答每条声明引用页面原文并可滚动定位
- 不可逆操作、密钥、步数/时长/金额限额均由代码强制执行
- CLI/Python/Node/Go SDK/MCP server 多接口，支持本地模型无密钥运行

## 适用场景

- 让 agent 在已登录的 Chrome 中完成下单、签到等网页任务
- 抓取页面信息并得到带原文引用、可核查的答案
- 在内网用本地模型跑浏览器自动化，数据不出网
- 为编码 agent 提供 MCP server 或 skill 形式的浏览器能力

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L15: - **It acts on what the page has.** Each page is indexed into the controls it has, and an LLM is shown them by numb
> L19: - **Answers you can check.** Every claim in a complete answer cites a verbatim quote from the page, with a link

## 星数曲线

```mermaid
xychart-beta
    title "agent-labs-dev/fastbrowse 星数(近 12 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-25", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 221 --> 238
    line [222, 223, 225, 229, 230, 231, 232, 234, 235, 236, 237, 237]
```

2026-11-11 222 → 2026-12-10 237（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2676829c0f03` · [字段定义](../../DATASET.md)*
