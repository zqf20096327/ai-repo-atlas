# krotname/dsh-opencode-go-usage

⭐ 3 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/krotname/dsh-opencode-go-usage) · 个人维护

**DSH 插件：一栏集中显示各家 LLM 用量配额与本地 GPU 状态**

面向 DeepSeek Harness（DSH）的用量监控插件，在 DSH 界面中以单行面板展示多个 provider 的配额窗口（5 小时/周/月）、套餐档位、余额与消费限额；同时对本地/私有 LLM 主机显示 RAM、load average、显存、温度等 GPU 指标（依赖 Prometheus 采集）。支持 RU/EN 双语界面、stale-while-error 容错、按 provider 超时、密钥仅存本机且无遥测。通过 dsh plugin 命令或 UI 安装，要求 DSH ^0.3.0-rc.4 与 Node.js 20+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个面板汇总 OpenCode Go、Codex、NanoGPT、RouterAI、OpenRouter、OpenAI API 等 provider 的配额、余额与消费限额
- 本地 GPU 指标：VRAM、负载、温度、功耗，按服务器分组，仅显示活跃模型
- stale-while-error 容错与按 provider 超时，密钥仅保留在主机、无遥测
- RU/EN 双语界面与键盘导航，附带 75 个测试（含 fuzz、TCP E2E、stress）

## 适用场景

- 在一个界面里同时盯多个 LLM 订阅/API 的剩余配额和消费限额
- 监控本地 GPU 服务器运行本地 LLM 时的显存与温度
- 多账号 OpenCode Go 用户按 RUNBOOK 添加账户并查看窗口重置

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L28: Или вручную: `dsh plugin --profile <profile> add https://github.com/krotname/dsh-opencode-go-usage`, включите `open
> L32: - **Все провайдеры в одной панели** — OpenCode Go, NanoGPT, Codex, RouterAI, OpenRouter, Antigravity / Cloud Code, 

## 星数曲线

```mermaid
xychart-beta
    title "krotname/dsh-opencode-go-usage 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ca20d71c8523` · [字段定义](../../DATASET.md)*
