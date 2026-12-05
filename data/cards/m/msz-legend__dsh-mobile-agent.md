# msz-legend/dsh-mobile-agent

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/msz-legend/dsh-mobile-agent) · 个人维护 · 中文 README

**手机安全接入 DSH Desktop 并让 Agent 操作安卓的插件**

作为 DSH Desktop 的插件运行：架设边缘网关让手机经密码绑定复用桌面同一份 Web UI（同源 WebSocket/RPC、流式输出），并将 16 项 Android 无障碍原子操作、规划执行、录制式教学与配方复用注册为 MCP 工具供 DSH Agent 调用。每条手机操作经电脑端人工审批卡确认，高危动作禁止自动放行；支持 Cloudflare/Tailscale/SakuraFrp 公网通道与 ntfy/Bark/飞书/钉钉等审批推送。需 DSH Desktop ≥0.1.0 与 Node ≥22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 项原子能力 + run_plan 多步编排，经 Android 无障碍服务执行
- 录制式示范 + VerifyLoop 校验 + 已验证配方复用（AppMemory）
- 强制人工审批闸门，超时/离线 fail-closed，高危动作双层黑名单
- 复用桌面同源 Web UI，支持 Cloudflare 命名隧道与 Tailscale 双通道容灾

## 适用场景

- 在手机上远程使用 DSH Desktop 并审批 Agent 操作
- 让 AI Agent 代为操作手机上的 App（先录制教学一次）
- 外出时通过公网隧道安全访问家里电脑上的 DSH

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L34: DSH Desktop 的 Web 界面只监听 `127.0.0.1`，手机无法直接访问。本项目在两者之间架一道**边缘网关（edge）**：手机经它加载的仍是桌面同一份 Web UI（同源 WebSocket、同源 RPC、流式
> L38: - **6 个 Agent 工具**：`phone_profile`（能力画像）/ `phone_control`（原子操作 + 规划）/ `run_plan` / `app_memory`（配方读写）/ `phone_learn
> L73: |DSH Desktop|**≥ 0.1.0**|插件宿主|

## 星数曲线

```mermaid
xychart-beta
    title "msz-legend/dsh-mobile-agent 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `60933bba253e` · [字段定义](../../DATASET.md)*
