# kilolonion/agent-vscreen

⭐ 220 · Kotlin · MIT · 推送 2026-12-04 · [GitHub](https://github.com/kilolonion/agent-vscreen) · [官网](https://github.com/kilolonion/agent-vscreen/releases/latest) · 个人维护 · 中文 README

**给手机/电脑/云端 AI agent 用的安卓后台虚拟副屏**

在安卓手机上创建一块不可见的虚拟显示屏，供外部 AI agent 在其上打开并操作应用（点击、滑动、输入、验证），主屏可同时正常使用；悬浮窗实时镜像并支持人工随时接管或停止。手机端不运行任何模型，任何支持 CLI、MCP 或 HTTP 的 agent 均可连接，按 agent 分配 token 与权限表，支付等高风险操作需生物识别/PIN 确认。需要 Android 11+ 及 Shizuku（或 root）权限，本地监听 127.0.0.1，远程经 Tailscale/SSH，云端公共 MCP 默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 隔离虚拟屏上真实后台执行：打开应用、点击、滑动、输入并逐步验证
- 模型无关：CLI / MCP / HTTP 三种接入方式，无内置 AI 模型
- 按 agent 的 token 与 6 行权限表，高风险操作需生物识别/PIN 确认
- 只读无障碍+端上 OCR（PP-OCRv6 / ML Kit）感知屏幕变化

## 适用场景

- 让 agent 在后台帮我操作手机应用，同时我自己继续用主屏
- 把手机、电脑或云端的 agent 接到手机上执行自动化任务
- 低风险步骤自动跑，输密码/验证码时人工接管

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **A background second screen on your Android phone, for any AI agent: on the phone, on a computer or in the cloud.*
> L46: - **Any agent, any model**: no AI model runs on the phone; anything speaking CLI, MCP, or HTTP can connect.

## 星数曲线

```mermaid
xychart-beta
    title "kilolonion/agent-vscreen 星数(近 23 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 32 --> 237
    line [49, 56, 61, 65, 67, 78, 107, 125, 131, 152, 155, 162, 164, 171, 172, 178, 191, 196, 208, 210, 215, 216, 220]
```

2026-11-10 49 → 2026-12-05 220（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1ce7adef8efc` · [字段定义](../../DATASET.md)*
