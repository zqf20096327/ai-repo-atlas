# 47thtechcorner/RayCodes_Freefall_Agent

⭐ 14 · HTML · 推送 2026-12-15 · [GitHub](https://github.com/47thtechcorner/RayCodes_Freefall_Agent) · [官网](https://youtu.be/VzX27g8t3XY) · 个人维护

**本地视觉 computer-use agent：让编程 agent 安全看见你的屏幕**

Freefall（walidboulanouar/freefall）的 MIT 许可开源语音与屏幕 computer-use agent，采用双脑架构：先用小型 Decider 在 736ms 内过滤请求，再唤醒较重的 Vision Planner 做深度视觉规划。通过 MCP 为 Google Antigravity、Claude Code 等编程 agent 提供屏幕视觉能力；默认预览点击坐标后再启用实时鼠标控制，屏幕数据与回放日志保留在本机，经本地 Ollama 模型运行。安装需 Ollama、qwen2.5vl:3b 模型与 Python 3.11+ 虚拟环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双脑架构：736ms Decider 过滤后再唤醒 Vision Planner
- 经 MCP 为 Antigravity/Claude Code 等提供屏幕视觉
- 点击坐标预览的默认安全机制，本地 Ollama 运行零遥测
- 六时钟性能剖析定位慢环节（截图/网络/推理/应用延迟）

## 适用场景

- 让编程 agent 直接看到 IDE 中的报错堆栈与 UI 问题
- 在 Chrome 中安全检查 GitHub PR 与 issue
- 需要屏幕自动化但数据不能离开本机的场景

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: > **Freefall (`walidboulanouar/freefall`)** is an MIT-licensed, open-source voice and screen computer-use agent that
> L40: - ⚡ **Two-Brain Latency Optimization**: Filter out harmless or risky requests in 736ms with a tiny Decider before w

## 星数曲线

```mermaid
xychart-beta
    title "47thtechcorner/RayCodes_Freefall_Agent 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-28", "2027-01-02"]
    y-axis "stars" 4 --> 15
    line [5, 10, 11, 12, 13, 14, 14]
```

2026-12-17 5 → 2027-01-02 14（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b230abce415c` · [字段定义](../../DATASET.md)*
