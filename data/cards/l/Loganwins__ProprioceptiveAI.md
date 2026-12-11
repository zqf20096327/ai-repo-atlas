# Loganwins/ProprioceptiveAI

⭐ 36 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/Loganwins/ProprioceptiveAI) · [官网](https://www.proprioceptiveai.com) · 个人维护

**本地 LLM 置信度可视化与行为探测工具：查看模型内部并转向**

面向运行本地模型（Ollama 或 Hugging Face 权重）的用户：逐 token 着色显示模型置信度、对不确定答案触发二次提问核对、以逐层图谱展示隐藏状态、提供内部状态探针（Behaviour）读数；Deluxe 版提供转向滑杆与已验证答案写入，记忆存于本地 SQLite。通过 pip 安装，浏览器/独立窗口运行，监听 127.0.0.1；公开仓库仅含客户端，专有后端实现与探针资产在仓库之外，需邮件激活 Deluxe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐 token 置信度着色与二次提问核对机制
- deep mode 逐层读取本地运行模型隐藏状态
- 转向滑杆：每个方向先经模型测试并设强度上限
- lens mcp 将本地模型接入 Claude Code/Cursor 等 agent

## 适用场景

- 检查本地模型在哪些词上置信度低
- 探索模型生成文本时的内部层活动与状态探针读数
- 让 Claude Code 等代理调用本地模型并读取其确定性
- 以 JSON-lines 事件把 Lens 接入脚本或流水线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: A free app for anyone running local AI with Ollama or Hugging Face. One command, no account, no
> L54: |**See inside** (deep mode)|A live layer-by-layer map of the network while it writes.|Runs the model's open weights
> L162: Or add just the MCP server: `lens mcp` runs Lens as an MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "Loganwins/ProprioceptiveAI 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-11"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-07 36 → 2026-12-11 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ba3952d8fa0b` · [字段定义](../../DATASET.md)*
