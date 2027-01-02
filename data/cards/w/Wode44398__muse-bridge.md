# Wode44398/muse-bridge

⭐ 38 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Wode44398/muse-bridge) · 个人维护 · 中文 README

**在 Muse agent VM 上一条消息部署 Claude Code 与多模型工作台**

通过向 Muse agent 发送一条消息完成部署：下载 release、校验 checksum、安装并注册自愈 watchdog，用户无需操作终端；部署后浏览器打开 URL 即可使用 Claude Code（基于官方 Claude Agent SDK，含子代理、会话恢复、权限审批等）及可选安装的多模型工作台 dimensio。支持手机/桌面/Android 应用访问、多用户邀请码、Model Hub 统一管理多家提供商的 API key。需要 Muse 账号；Claude Code 需 Claude Pro/Max 订阅，dimensio 需至少一家模型提供商的 API key。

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

- 一条消息完成部署，约 5–10 分钟，无需终端操作
- 基于官方 Claude Agent SDK 的完整 Claude Code 功能（子代理、会话恢复、diff 审查）
- Model Hub 统一接入多家提供商 endpoint 并分配给 Claude/dimensio/Media Studio
- watchdog 在 VM 重启后 60 秒内恢复服务，支持自动更新与回滚

## 适用场景

- 在 Muse VM 上快速部署浏览器可访问的 Claude Code 工作区
- 用手机或电脑远程操作服务器上的编程 agent
- 多用户共享一套自托管 agent 工作台并按成员控制权限

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **One-message deployment of Claude Code on your Muse agent VM.** Once it's installed, open a URL in any browser, on 
> L7: Muse does the whole deployment for you. Send it one message and it downloads the release, asks you four questions, i
> L20: - **dimensio, a multi-model workspace.** Its models come from the Model Hub and you can switch at any time. It has 

## 星数曲线

```mermaid
xychart-beta
    title "Wode44398/muse-bridge 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-16", "2026-12-21", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 32 --> 39
    line [33, 34, 35, 36, 37, 38, 38]
```

2026-12-04 33 → 2027-01-02 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0de8dc92ec84` · [字段定义](../../DATASET.md)*
