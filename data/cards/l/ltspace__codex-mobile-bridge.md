# ltspace/codex-mobile-bridge

⭐ 11 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ltspace/codex-mobile-bridge) · 个人维护 · 中文 README

**自托管移动端网页界面：手机访问本地 Codex 会话**

运行于 Windows 回环接口的自托管 Web 桥接服务，通过 Tailscale Serve 让手机在私有 tailnet 内访问本地 Codex CLI 会话。功能包括会话列表切换（Codex/OpenClaw）、模型与推理档位选择、消息排队、SSE 流式响应、会话接管、PWA 安装、看门狗自动恢复与 blue-green 升级，并可自动跟踪 npm 上 Codex CLI 的稳定版更新。无运行时 npm 依赖，界面支持中英文。面向 ChatGPT Desktop 应用未显示 Remote/Connections 的用户。需 Windows 10/11、Node.js 20+、已登录的 Codex CLI 与 Tailscale。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机经 Tailscale tailnet 私有访问本地 Codex 会话，无需公网暴露
- SSE 流式响应、消息排队与会话接管（含 Windows 锁属主校验）
- PWA 安装、离线静态界面、看门狗恢复与 blue-green 重启
- 自动检查并安装 npm 上 @openai/codex 稳定版更新，支持回滚

## 适用场景

- 在手机上查看和继续电脑上的 Codex 编程会话
- 在私有 tailnet 内远程向本地 Codex 发送排队任务
- 管理 Codex CLI 的自动更新与会话恢复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A self-hosted web interface for accessing local Codex conversations from a phone.
> L55: - Choose a model and its supported reasoning level for a new or existing
> L92: - Codex CLI installed and signed in

## 星数曲线

```mermaid
xychart-beta
    title "ltspace/codex-mobile-bridge 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 12
    line [3, 11, 11]
```

2026-10-18 3 → 2026-12-31 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `39b2131df3bf` · [字段定义](../../DATASET.md)*
