# streamlit/streamlit

⭐ 46,955 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/streamlit/streamlit) · [官网](https://streamlit.io) · 组织维护

**面向开发者与 agent 的 Python 数据应用与仪表盘框架**

用纯 Python 编写数据应用与仪表盘的框架，应用无需独立前端或 API 层，框架内置界面、状态、缓存、登录、主题等机制。支持 KPI 仪表盘、预测类应用、审批工作流应用，以及基于 st.chat_input、st.write_stream 等组件的 AI 聊天与 agent 应用。提供 pip 安装、streamlit skills 命令为编码 agent 安装技能文件，AppTest 支持无浏览器测试，MCP 客户端可将应用作为工具调用。应用可部署在自建云、Community Cloud 或 Snowflake 内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 22,319 位贡献者
- 涨星:近 1 天 **+15**(自 20261016 起算)
- 安装:pypi 包 `streamlit` 月下载 19,368,322

## 能力要点

- 纯 Python 单层编写数据应用，无需独立前端与 API 层
- streamlit skills 命令为 Claude Code 等 agent 安装专家技能
- 应用可作为 MCP 工具被 Claude、ChatGPT、Cursor 等客户端调用
- AppTest 支持无浏览器驱动应用并回读数据，可集成到 CI

## 适用场景

- 搭建收入、运营类 KPI 仪表盘与 BI 工具替代界面
- 构建带情景杠杆的预测与模拟应用
- 让编码 agent 直接生成并维护数据应用
- 开发面向数据的 AI 聊天与 agent 应用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Streamlit is the agent-native data app framework.** Use it for dashboards, forecasting
> L117: - **Built for agents.** Agents drive the running app without a browser, read the numbers
> L120:  also a tool: Claude, ChatGPT, Cursor, or any other MCP client can use it with the same

## 星数曲线

```mermaid
xychart-beta
    title "streamlit/streamlit 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 46463 --> 46999
    line [46507, 46516, 46528, 46535, 46560, 46574, 46599, 46609, 46636, 46646, 46663, 46686, 46709, 46720, 46733, 46744, 46754, 46766, 46777, 46808, 46821, 46834, 46853, 46867, 46910, 46938, 46955]
```

2026-11-26 46,507 → 2026-12-25 46,955（+448）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ce0cc3e7b8f0` · [字段定义](../../DATASET.md)*
