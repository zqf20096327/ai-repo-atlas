# Btluo1/codeb-desktop

⭐ 55 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Btluo1/codeb-desktop) · 个人维护 · 中文 README

**AI 编程 CLI 的 API 中转站桌面客户端：一键配置密钥接入多模型**

本仓库开源的是 Codeb 大模型 API 中转站的 Electron 桌面客户端；中转站后端部署在 Cloudflare Workers，将多上游渠道汇聚为 OpenAI/Anthropic/Gemini 兼容接口，用 cb- 密钥按量计费调用。客户端负责把中转站 Base URL 与密钥一键写入 20 种 AI 编程 CLI（自动安装、注入环境变量、写配置文件），并在内置 PTY 终端启动，另提供密钥管理、余额查看、USDT/USDC 充值、环境检测、托盘与自动更新。客户端不做流量转发，CLI 配置后直连中转站；后端源码不在本仓库内。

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

- 一键安装并配置 20 种 AI 编程 CLI（密钥注入、模型参数、配置文件写入）
- 内置 node-pty + xterm.js 伪终端，支持交互式 TUI 与多标签页
- 中转站提供 OpenAI/Anthropic/Gemini 三协议统一端点与密钥池自动切换
- 支持 ETH/BSC/TRON 网络 USDT/USDC 充值与兑换码充值

## 适用场景

- 给 Claude Code、Codex CLI 等编程 CLI 统一配一把中转密钥
- 用一个账户按量调用多家厂商的文本/图像/音频/视频模型
- 不想手改配置文件，通过图形界面管理 CLI 安装与模型切换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **Codeb 是一个多厂商大模型 API 中转站（API Relay / 统一 API 网关）**，线上中转服务地址为 <https://code.btluo.com>。它把多条上游渠道的模型能力汇聚成统一的 OpenAI /
> L7: > **本仓库开源的是 Codeb 中转站的 PC 桌面客户端**：基于 Electron 构建，帮你把中转站的 Base URL 和密钥一键写入 20 种主流 AI 编程 CLI 并启动。你也可以不用桌面客户端，直接拿中转站密钥接
> L253: 本仓库只开源 **Codeb 中转站的桌面客户端**。Codeb 的后端是一套独立部署在 Cloudflare Workers 上的 **大模型 API 中转站服务**（线上地址 <https://code.btluo.com>

## 星数曲线

```mermaid
xychart-beta
    title "Btluo1/codeb-desktop 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2026-12-28 55 → 2026-12-31 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `1ddffb94720a` · [字段定义](../../DATASET.md)*
