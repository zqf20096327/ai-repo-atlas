# streamlit/streamlit

⭐ 46,821 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/streamlit/streamlit) · [官网](https://streamlit.io) · 组织维护

**数据应用与仪表盘框架，供人类与编码 agent 编写**

Python 编写的数据应用框架：无需单独前端或 API 层，框架负责界面、状态、缓存、登录、主题等公共部分，团队只写业务逻辑。README 给出三类典型应用（KPI 仪表盘、预测应用、审批工作流应用），并支持 AI 聊天/agent 应用组件（st.chat_input 等）。安装为 pip 一条命令，可通过 streamlit skills 为编码 agent 安装技能文件，应用可部署到 Community Cloud。外部贡献目前暂停接受 pull request，仅接受 issue、文档与组件等形式。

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

- 纯 Python 单层应用，无独立前端与 API 层
- 内置登录（st.login）、缓存、主题、状态管理
- agent 可通过 AppTest 无浏览器驱动应用并将应用作为 MCP 工具使用
- @st.fragment 局部刷新与后台缓存刷新支持大数据仪表盘

## 适用场景

- 给业务团队搭建收入、运营类 KPI 仪表盘
- 做带 what-if 参数的需求预测与定价模拟应用
- 搭建审批、签核、数据质量分类等内部工作流应用
- 构建基于数据的 AI 聊天与 agent 应用界面

## 场景标签

`数据分析` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Streamlit is the agent-native data app framework.** Use it for dashboards, forecasting
> L54: Streamlit is also great for AI chat and agent apps
> L117: - **Built for agents.** Agents drive the running app without a browser, read the numbers

## 星数曲线

```mermaid
xychart-beta
    title "streamlit/streamlit 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 46408 --> 46858
    line [46445, 46460, 46468, 46482, 46483, 46507, 46516, 46528, 46535, 46560, 46574, 46599, 46609, 46636, 46646, 46663, 46686, 46709, 46720, 46733, 46744, 46754, 46766, 46777, 46808, 46821]
```

2026-11-20 46,445 → 2026-12-19 46,821（+376）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `74055b449d89` · [字段定义](../../DATASET.md)*
