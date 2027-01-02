# taylorsegell/hermes-inlay

⭐ 88 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/taylorsegell/hermes-inlay) · 个人维护

**Hermes Desktop 插件：让 agent 回答以图表/表格/表单面板呈现**

面向 Hermes Desktop 的插件，当面板形式比纯文本更直观时，让 agent 在聊天中直接绘制小型面板（board），包含指标、可排序表格、折线/柱状图、短表单等 1-12 个块；用户正常提问即可，无需点名插件，点击按钮/选项/表单会以用户名发出一条聊天消息，且每块仅可作答一次后锁定。依赖 Hermes 1.1.0+（旧版需装 0.1.0），支持 13 套主题与自定义强调色；插件本身不发送任何网络请求，数据由 agent 侧的模型服务商接收。作者仅在 macOS Apple silicon 上手工验证，Windows/Linux/Webapp 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 面板块类型：指标、表格、折线/柱状图、文本、分组容器及可交互的 actions/choice/form
- 点击仅发送一条以用户名命名的聊天消息，不可运行工具或打开链接
- 13 套明暗主题与强调色，全部打开的面板同步应用
- 隐私声明：插件不外发数据，构建时校验无额外网络调用

## 适用场景

- 让周报、订单等数据在聊天里以仪表盘图表呈现
- 用可点击的按钮和表单替代长篇问答
- 按个人喜好统一换肤聊天内的数据面板

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Hermes Inlay is a plugin for Hermes Desktop that lets the agent answer with a small board, drawn right in the chat,
> L57: The agent decides when a board helps and when plain text is fine. A board holds 1 to 12 blocks.

## 星数曲线

```mermaid
xychart-beta
    title "taylorsegell/hermes-inlay 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 92
    line [39, 57, 61, 67, 83, 87, 88, 88]
```

2026-12-25 39 → 2027-01-02 88（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `40aeb744cc61` · [字段定义](../../DATASET.md)*
