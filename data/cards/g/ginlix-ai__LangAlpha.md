# ginlix-ai/LangAlpha

⭐ 2,420 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ginlix-ai/LangAlpha) · [官网](https://langalpha.ai) · 组织维护 · 中文 README

**面向个人交易者的 agentic trading 框架：研究、建仓、盯盘一体化**

以投资研究为中心的 agent 工作环境：每个论点对应一个 workspace，研究、估值、下单与盯盘在循环中互相反哺。多 agent 并行读取 SEC 文件、行情与宏观数据并运行代码；支持定时与价格触发的自动化任务；产出 Excel 模型、PDF/HTML 报告与交互式 dashboard。订单在主机端受权限约束，经统一受控路径送达券商。支持托管版与自托管（桌面应用或 Docker 源码部署），需 Python 3.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行研究：读文件、拉行情、跑代码，可中途追加指令
- workspace 持久化文件、对话与 agent 笔记，会话间延续
- 定时与价格触发自动化，结果可投递到 Slack/Discord/Telegram/飞书/iMessage
- 券商连接权限由主机端强制执行，订单走单一受控路径

## 适用场景

- 围绕一只股票建立研究论点并随新证据更新仓位
- 让 agent 定期检查模型假设并在价格突破时提醒我
- 生成卖方风格的首评报告、DCF 工作簿与交互式图表

## 场景标签

`金融量化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Open-source AI agents that research the market, build the thesis,
> L6:  and trade your own brokerage account within the permissions you set.
> L110: - **Limits that hold whatever the model does.** What each connection may do, which orders wait for your approval, 

## 星数曲线

```mermaid
xychart-beta
    title "ginlix-ai/LangAlpha 星数(近 25 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2317 --> 2429
    line [2326, 2330, 2333, 2335, 2338, 2341, 2348, 2351, 2350, 2351, 2352, 2354, 2356, 2358, 2360, 2362, 2368, 2372, 2380, 2389, 2391, 2393, 2408, 2411, 2420]
```

2026-11-19 2,326 → 2026-12-18 2,420（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `a74d6a62ec28` · [字段定义](../../DATASET.md)*
