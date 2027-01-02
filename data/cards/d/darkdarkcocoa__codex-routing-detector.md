# darkdarkcocoa/codex-routing-detector

⭐ 34 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/darkdarkcocoa/codex-routing-detector) · [官网](https://darkdarkcocoa.github.io/codex-routing-detector/intro/) · 个人维护 · 中文 README

**检测 Codex 实际返回模型与请求是否一致的 Windows 工具**

通过读取 Codex 服务端响应中的 model 字段，检查用户请求的模型与实际服务的模型是否一致，输出 REROUTED/ok/UNSUPPORTED 等判定。实现机制：以 trace 日志运行 codex exec 并读取 WebSocket 响应对象，或用 mitmproxy/内置 CONNECT 代理做字节级转发解码；提供子代理模型映射与实时会话监控。依赖已登录 ChatGPT 的 Codex CLI 或 Desktop，live monitor 仅支持 CLI；检测会产生按 Codex 计费的少量请求。提供 Windows exe 与 CLI。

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

- 读取服务端 response.model 判定请求模型与实际服务模型是否一致
- 子代理映射：展示每个 sub-agent 实际获得的模型
- Live monitor 通过本地代理逐条观察 Codex CLI 会话
- 提供 Wire mode（mitmproxy）与手工 PowerShell/bash 检查方法

## 适用场景

- 检查 Codex 请求的模型是否被服务器替换
- 排查子代理实际使用的模型
- 工作中实时监控 Codex CLI 会话的模型服务情况
- 收集 rerouted 证据报告（响应 id、时间、请求/服务模型对）

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L24: Codex always *says* it's using the model you picked. This app asks the **server** instead, and
> L37: - 🔭 **Live monitor**: watches your own Codex CLI session as you work, reply by reply, at no extra cost.
> L184: **Check** runs the real `codex exec` with

## 星数曲线

```mermaid
xychart-beta
    title "darkdarkcocoa/codex-routing-detector 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 35
    line [24, 26, 25, 27, 28, 29, 30, 31, 32, 33, 34, 34]
```

2026-12-04 24 → 2027-01-02 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `938091ad6958` · [字段定义](../../DATASET.md)*
