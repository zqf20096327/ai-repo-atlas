# web-casa/divemakeup

⭐ 1,624 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护

**桌面 AI 伴侣：看屏幕、指路或代操作，BYOK 多模型**

开源桌面 AI 伴侣，纯 Go 实现、约 30 MB 内存、无 Electron，覆盖 macOS 14+/Windows/Linux。通过实时语音接收指令，读取用户授权的屏幕内容后以两种方式协助：代为点击输入（含 Full Auto/AI Auto/Approval/Read-Only 四种安全模式，终端命令、支付、删除前默认询问），或在屏幕上圈注并讲解操作步骤。模型由用户自备（云端 API 或本地 llama-server/Ollama 等），并提供 MCP 2.0 server（stdio/HTTP）供其他 agent 接入。安装包经签名公证，也可用 Go 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种协助模式：代操作（代点代输）与圈注讲解
- 四种安全模式，敏感操作（终端/支付/删除）默认先询问；动作可撤销可重放
- BYOK：云端 Qwen/Gemini/OpenAI 等、本地 llama-server/Ollama/LM Studio 等、订阅 CLI 桥接
- 多进程纵深防御架构与 MCP 2.0 server（stdio + loopback HTTP/SSE）

## 适用场景

- 用语音让 AI 代为完成填表、整理文件、回复邮件等桌面操作
- 让 AI 在屏幕上圈出控件并讲解，学习自己完成操作
- 通过 MCP 把桌面控制能力接入其他 agent
- 在虚拟机中以 Full Auto 模式跑自动化任务

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L15:  An open-source AI companion for your desktop. It sees your screen, then points the way or does it for you.
> L54: - **Do it for me** — it clicks and types for you. Except in Full Auto, it asks first for terminal commands, payment
> L88: - **Cloud, with live voice:** Qwen, Gemini, OpenAI, Doubao, MOSS and others. Platforms such as OpenRouter or OpenCo
> L89: - **Local, at no cost:** the built-in `llama-server`, or Ollama, LM Studio, Lemonade and oMLX.

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 26 --> 1760
    line [170, 674, 987, 1167, 1295, 1335, 1386, 1431, 1472, 1514, 1525, 1587, 1607, 1616, 1616]
```

2026-12-18 170 → 2027-01-02 1,616（+1,446）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `27b30862766a` · [字段定义](../../DATASET.md)*
