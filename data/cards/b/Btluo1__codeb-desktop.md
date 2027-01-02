# Btluo1/codeb-desktop

⭐ 55 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Btluo1/codeb-desktop) · 个人维护 · 中文 README

**AI 编程 CLI 启动器：一键配置 17 款编程 CLI 并接入中转 API**

Codeb API 中转站的 Electron 桌面客户端，负责一键安装与配置 17 款 AI 编程 CLI（Claude Code、Codex CLI、Gemini CLI 等），注入 cb- 中转密钥、写入配置文件并在内置 PTY 终端启动；提供密钥与余额管理、环境检测、系统托盘、中英双语界面与自动更新。桌面端只写配置和启动进程，模型流量由 CLI 直达中转站；后端中转服务源码不在本仓库，客户端可改为指向自建后端。MIT 许可开源，提供 Windows/macOS/Linux 打包。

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

- 一键安装、配置并启动 17 款 AI 编程 CLI
- 内置 node-pty + xterm.js 多标签 PTY 终端与文件浏览器
- 中转站支持 OpenAI/Anthropic/Gemini 三协议统一接入，一个 cb- 密钥调用多厂商模型
- OAuth 登录、USDT/USDC 与兑换码充值、electron-updater 自动更新

## 适用场景

- 在一个桌面应用里安装、配置和启动多款 AI 编程 CLI 处理同一项目
- 用一个中转密钥在多个 CLI 间切换不同厂商的模型
- 自部署后端后用桌面客户端管理密钥、余额与模型目录

## 场景标签

 · 领域:开发工具/LLM 基础设施

## 证据(README 行号)

> L7: **Codeb Desktop** is an open-source launcher for 17 AI coding CLIs. Set up your tools in one click, choose the lates
> L25: - **中转站负责「统一接口 + 渠道调度 + 计费」** — 接收标准协议请求，在多上游渠道的密钥池中选路转发，处理重试切换、流式输出与按量扣费；模型来自中转站上游渠道池，并非单一模型厂商官方直营，可用型号随上游渠道实时变化。
> L26: - **桌面客户端负责「一键配置 + 本地启动」** — 自动安装 CLI、注入 `cb-` 中转密钥与模型参数、写入配置文件、在内置 PTY 终端启动；提供密钥管理、余额与用量查看、环境检测、系统托盘、中英双语界面与自动更新。

## 星数曲线

```mermaid
xychart-beta
    title "Btluo1/codeb-desktop 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-12-28 55 → 2027-01-02 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `fa0954cb174b` · [字段定义](../../DATASET.md)*
