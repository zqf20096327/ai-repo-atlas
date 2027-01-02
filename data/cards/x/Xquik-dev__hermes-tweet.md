# Xquik-dev/hermes-tweet

⭐ 44 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Xquik-dev/hermes-tweet) · [官网](https://docs.xquik.com/guides/hermes-tweet) · 组织维护

**Hermes Agent 的 X (Twitter) 数据插件：搜索推文与监控账号**

为 Hermes Agent 提供接入 Xquik X (Twitter) 数据 API 的插件，封装 182 个 OpenAPI 生成的端点，覆盖推文搜索、读取用户资料与时间线、趋势查看、导出粉丝、账号监控与发帖等任务。工具按只读（tweet_read）与写入/操作（tweet_action）分离，后者默认关闭且每次操作前请求用户批准；附带一个 Hermes Skill、两个斜杠命令和本地目录检索工具 tweet_explore。依赖 Hermes 核心自带的 httpx，无需额外 Python 包，需要 Xquik API key 与付费计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 182 个 OpenAPI 生成端点，含 96 个预付费读取与 21 个直接 MPP 路由
- tweet_read / tweet_action 分离，写操作默认关闭且需逐次批准
- 无 API key 时仅暴露 tweet_explore 目录检索工具，不产生调用
- 提供 TwitterAPI.io 路由迁移对照表与预付费 guest wallet / MPP 402 付费路径

## 适用场景

- 让 Hermes Agent 按自然语言搜索最近一天的推文
- 持续监控某 X 账号的新帖子并逐条展示
- 导出指定账号的粉丝列表
- 经批准后由 Agent 代发推文或回复

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L6: Hermes Tweet brings the Xquik X (Twitter) data API to Hermes agents, documented at docs.xquik.com.
> L26: hermes plugins install Xquik-dev/hermes-tweet --enable

## 星数曲线

```mermaid
xychart-beta
    title "Xquik-dev/hermes-tweet 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 41 --> 45
    line [42, 43, 44, 44]
```

2026-12-03 42 → 2027-01-02 44（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0878669efeb5` · [字段定义](../../DATASET.md)*
