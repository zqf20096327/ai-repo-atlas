# itsflownium/mercury-hermes-rust-rewrite

⭐ 224 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/itsflownium/mercury-hermes-rust-rewrite) · 组织维护 · 中文 README

**Hermes Agent 的原生 Rust 桌面客户端，替代 Electron 版**

面向 Hermes Agent 用户的跨平台桌面应用与 agent 引擎，覆盖 Windows/macOS/Linux，无需 Electron 与独立 Python 后端。功能包括流式聊天与工具审批、@文件/文件夹引用、附件与分支、/learn 技能起草与逐文件审批、内置 Reliquary 持久记忆、本地语音识别（含唤醒词）、cron 定时任务、MCP 与 Python 插件、多网关连接。以安装包/压缩包分发；Linux tar 需自行安装 WebKitGTK 等依赖。为社区项目，非 Nous Research 官方发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /learn 技能起草，变更逐文件审批后生效
- 内置 Reliquary 持久记忆，项目与个人记忆分离存储
- Windows/Linux 本地语音识别，支持自定义唤醒词
- 安装包体积与空闲内存较原版 Hermes Desktop 显著降低

## 适用场景

- 在三大桌面系统运行 Hermes Agent 并管理聊天、技能与记忆
- 通过对话让 agent 代为执行带工具审批的任务
- 用 cron 例程定时执行监控或数据收集任务
- 团队通过网关进行成员注册与角色访问管理

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5: **Mercury is a native Rust desktop app and agent engine for Hermes. No Electron and no separate Python backend to in
> L85: - **Chat:**
> L92:  - Nous Portal, OpenAI Codex, xAI, MiniMax and Qwen device sign-ins;

## 星数曲线

```mermaid
xychart-beta
    title "itsflownium/mercury-hermes-rust-rewrite 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 18 --> 238
    line [36, 37, 38, 133, 167, 178, 183, 193, 205, 220]
```

2026-12-06 36 → 2026-12-18 220（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9392872a78f9` · [字段定义](../../DATASET.md)*
