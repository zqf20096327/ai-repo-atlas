# Kailian5922/agy-go

⭐ 16 · Dart · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Kailian5922/agy-go) · 个人维护 · 中文 README

**在 Android 手机本机运行 Google Antigravity CLI 的客户端**

非官方开源 Android 客户端与本机运行时，无需 Root 与 Termux，直接运行未经修改的 Google 官方 agy 二进制：默认以 Android Bionic 原生模式运行，可切换到可选的 PRoot Ubuntu 24.04 容器模式获取完整 Linux 工具链。通过 ACP 协议或 SSH 连接引擎，提供 Gemini/Claude 模型切换与额度面板，管理 MCP/Skills/Custom Agents/Hooks/Plugins 等官方扩展机制，内置 Shizuku 虚拟屏手机操控、像素桌宠与液态玻璃 UI。以 APK 安装包分发，声明 AGPL-3.0 并遵循 Antigravity 条款第 6 条。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 Root 免 Termux，原生 Bionic 与 PRoot Ubuntu 24.04 双模式运行官方 agy 二进制
- 通过 ACP/SSH 连接，管理 MCP、Skills、Custom Agents、Hooks、Plugins 全套扩展
- Shizuku 虚拟屏 + 无障碍双后端的 MCP 手机操控，含 SafetyGate 三档安全门与审计日志
- Google OAuth 与 GEMINI_API_KEY 双认证，支持 5h/周额度查看

## 适用场景

- 在手机上直接使用 Antigravity CLI 进行 agent 会话与编码任务
- 通过 SSH 遥控远程机器上的 agy 并浏览编辑文件
- 在手机上配置和管理 MCP 服务、技能与自定义 Agent
- 让 agent 通过 MCP 工具操控手机（受安全门与拦截规则约束）

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Google Antigravity CLI (<code>agy</code>) 的 Android 手机客户端、本机运行环境与全功能助手
> L15: > **English Summary:** **AGY Go** is an unofficial open-source Android client and on-device runtime for Google **An
> L48:  - **默认原生模式**：直接拉取并校验（SHA-512）Google 官方发布的 Android 原生 Bionic `agy` 二进制，由 Android 前台服务（`AgyService`）托管 `agy acp` 并通过

## 星数曲线

```mermaid
xychart-beta
    title "Kailian5922/agy-go 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 17
    line [3, 5, 6, 9, 12, 14, 15, 16, 16]
```

2026-12-12 3 → 2026-12-26 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6034cb9e940c` · [字段定义](../../DATASET.md)*
