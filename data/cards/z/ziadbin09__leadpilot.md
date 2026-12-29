# ziadbin09/leadpilot

⭐ 3 · Python · 推送 2026-11-24 · [GitHub](https://github.com/ziadbin09/leadpilot) · 个人维护

**为网站访客提供线索评分与自动约谈的 AI 销售助手**

LeadPilot 是一个面向网站所有者的销售助手：访客通过聊天组件提问后，Agent 逐条询问需求、预算、时间线与决策身份，AI 只负责抽取事实，评分由固定规则表计算（0-100 分，分 hot/warm/cold 三档），捕获有效邮箱后通过工具调用在 Google Calendar 或内置演示日历上预约 30 分钟会议，业主在 dashboard 查看统计与逐项得分。技术栈为 Python 3.11+ / FastAPI / SQLite，默认通过 openai SDK 兼容端点调用 Gemini，改 .env 三行可切换到其他 OpenAI 兼容 API（需支持 tool calling）。限制：/leads 与 dashboard 无登录验证，会话存于内存，重启即失。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可解释评分：AI 只提取事实，分值由 app/scoring.py 中固定规则表计算
- 真实预约：提供实际空闲时段、防重复预订、写入 Google Calendar 或演示日历
- Provider-agnostic：默认 Gemini，改三个环境变量可切换 Groq/NVIDIA/OpenAI 等兼容 API
- 79 个 pytest 测试，使用 stub 模型与假日历，无需网络与 API key

## 适用场景

- 给网站加一个自动接待、资格确认并预约通话的聊天助手
- 按预算/时间线/决策权对线索做可解释打分并排序跟进
- 用演示日历和数据低成本跑通一个销售线索自动化 demo

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **An AI sales assistant that chats with your website visitors, qualifies them, and books the call — while you sleep.
> L34: - 🎯 **Explainable lead scoring** — the AI only collects facts; plain, tested code does the math (hot / warm / cold)
> L95: |AI|Google Gemini via the `openai` SDK (OpenAI-compatible endpoint), function / tool calling|

## 星数曲线

```mermaid
xychart-beta
    title "ziadbin09/leadpilot 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `15a04cd67bc9` · [字段定义](../../DATASET.md)*
