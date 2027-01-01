# darkdarkcocoa/codex-routing-detector

⭐ 34 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/darkdarkcocoa/codex-routing-detector) · [官网](https://darkdarkcocoa.github.io/codex-routing-detector/intro/) · 个人维护

**检测 Codex 请求实际由哪个模型应答的 Windows 桌面工具**

面向 OpenAI Codex（CLI/Desktop）用户的小型检测工具：通过运行带 trace 日志的 codex exec 读取服务端 response.model 字段，比对请求模型与实际应答模型，输出 ok/rerouted/unsupported/error 等判定。提供单次 Check、持续监控本地 Codex CLI 会话的 Live monitor、子代理路由图谱与 mitmproxy 抓包的 Wire mode。数据仅留在本机，仅有的外部调用是 release 检查。Windows 提供 exe 安装包，Python 3.8+ 可经 pipx 从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取服务端 response.model 字段比对请求/实际应答模型
- Live monitor 通过本地 CONNECT 代理逐条监控 Codex CLI 会话
- 子代理模式绘制各 sub-agent 的路由映射
- 支持 mitmproxy 抓包的 Wire mode 与 JSON/文本证据导出

## 适用场景

- 怀疑 Codex 静默更换了应答模型时做验证
- 开发过程中持续监控 Codex CLI 会话的实际路由
- 收集 Rerouted 证据并生成报告反馈

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: Codex always *says* it's using the model you picked. This app asks the **server** instead, and
> L166: inside Codex logs every server message verbatim, and the app reads `response.model` from

## 星数曲线

```mermaid
xychart-beta
    title "darkdarkcocoa/codex-routing-detector 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 23 --> 35
    line [24, 26, 25, 27, 28, 29, 30, 31, 32, 33, 34]
```

2026-12-03 24 → 2027-01-01 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `5567f079378a` · [字段定义](../../DATASET.md)*
