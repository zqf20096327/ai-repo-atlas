# darkdarkcocoa/codex-routing-detector

⭐ 28 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/darkdarkcocoa/codex-routing-detector) · [官网](https://github.com/darkdarkcocoa/codex-routing-detector/releases/latest) · 个人维护

**检测 Codex 请求实际由哪个模型响应的 Windows 工具**

面向使用 OpenAI Codex（CLI 或 Desktop）的用户：向服务器发起探测请求，读取服务端响应中的 model 字段，判断实际服务模型与请求模型是否一致，输出 ok/rerouted/unsupported/error 等判定。提供单次 Check（约 30 秒）、基于本地代理的实时监听（逐条显示会话回复的模型名）、以及 mitmproxy 抓包的 Wire mode；支持命令行参数（模型、重复次数、JSON 输出）与退出码用于自动化。数据仅保存在本地临时目录，依赖已登录 ChatGPT 的 Codex CLI。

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

- 读取服务端 response.model 字段判定实际服务模型（rerouted/ok/unsupported 等六种判定）
- 实时监听：内置本地 CONNECT 代理逐条展示会话回复的模型名
- Wire mode 通过 mitmproxy 与临时证书在包层面取证
- 支持命令行探针、重复运行、JSON 报告与退出码

## 适用场景

- 核查自己调用的 Codex 模型是否被静默替换
- 会话过程中持续监听每条回复实际来自哪个模型
- 生成包含响应 ID 与时间戳的报告用于提交问题

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: Codex always *says* it's using the model you picked. This app asks the **server** instead, and
> L31: - 👀 **Live monitor**: watches your own Codex CLI session as you work, reply by reply, at no extra cost.
> L159: **Check** runs the real `codex exec` with

## 星数曲线

```mermaid
xychart-beta
    title "darkdarkcocoa/codex-routing-detector 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23 --> 29
    line [24, 26, 25, 27, 28]
```

2026-11-24 24 → 2026-12-23 28（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5f0379dcc06b` · [字段定义](../../DATASET.md)*
