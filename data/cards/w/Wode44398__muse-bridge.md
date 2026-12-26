# Wode44398/muse-bridge

⭐ 37 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Wode44398/muse-bridge) · 个人维护 · 中文 README

**在 Muse agent VM 上一条消息部署 Claude Code 与多模型工作台**

面向 Muse agent VM 用户的部署工具：向 Muse 发送一条预置消息即可自动下载 release、校验 checksum、完成安装并注册 watchdog，全程无需终端操作，约 5-10 分钟。部署后通过浏览器（手机/桌面/Android 应用）使用完整 Claude Code（基于官方 Claude Agent SDK），可选安装 dimensio 多模型工作台，模型来自 Model Hub 中配置的各 provider。支持多用户邀请、临时/自有域名地址、自动更新与回滚。前提条件：Muse 账号；Claude Code 需 Claude Pro/Max 订阅 token，dimensio 需至少一家 provider 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条消息触发 Muse 自动部署，注册自愈 watchdog（VM 重启后 60 秒内恢复）
- 基于官方 Claude Agent SDK 的完整 Claude Code：subagents、上下文压缩、会话恢复
- Model Hub 统一接入多 provider，模型可分配给 Claude、dimensio 或 Media Studio
- Android 应用与 Windows 桌面客户端连接同一服务

## 适用场景

- 在 Muse VM 上通过手机浏览器使用 Claude Code 写代码、操作文件
- 为多人分发邀请码搭建多用户 agent 工作区
- 在一个界面切换使用 DeepSeek/Kimi/GLM/Qwen 等多家模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **One-message deployment of Claude Code on your Muse agent VM.** Once it's installed, open a URL in any browser, on 
> L7: Muse does the whole deployment for you. Send it one message and it downloads the release, asks you four questions, i
> L20: - **dimensio, a multi-model workspace.** Its models come from the Model Hub and you can switch at any time. It has 

## 星数曲线

```mermaid
xychart-beta
    title "Wode44398/muse-bridge 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-11-27 33 → 2026-12-26 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `21e18c609e09` · [字段定义](../../DATASET.md)*
