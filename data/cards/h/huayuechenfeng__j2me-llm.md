# huayuechenfeng/j2me-llm

⭐ 10 · Java · 推送 2026-07-30 · [GitHub](https://github.com/huayuechenfeng/j2me-llm) · [官网](https://github.com/huayuechenfeng/j2me-llm/releases/latest) · 个人维护 · 中文 README

**在 J2ME 老手机上运行 OpenAI 兼容 LLM 聊天的客户端**

面向 CLDC 1.1 / MIDP 2.0 手机与 Java ME 模拟器的轻量 Chat Completions 客户端，当前版本 v0.4.1。功能覆盖多对话管理、消息编辑/重新生成、思考模式控制、联网搜索注入、多模态图片（默认关闭）与内存预算档位。针对旧 TLS 设备提供 Node.js 局域网网关代理 HTTPS 上游；离线 HTML 生成器可生成 .j2cfg 配置包经蓝牙导入。通过 PowerShell 脚本从源码构建，发布 JAR/JAD 安装包，已按 W995 实机验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 OpenAI/DeepSeek/Kimi/自定义四档案，Key、模型、聊天历史彼此隔离
- Node.js 局域网网关让旧 TLS 手机以 HTTP 访问现代 HTTPS 上游
- 离线 .j2cfg 配置包生成器，支持蓝牙导入与 CRC-32 校验
- 多档内存预算（消息数/字符数/图片大小）适配低端设备

## 适用场景

- 在老式 Java 功能机上直接与 LLM 对话
- 通过网关绕过旧设备 TLS 兼容性问题
- 预生成配置包给功能机用户分发模型档案

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: J2ME LLM 是一个面向 CLDC 1.1 / MIDP 2.0 手机和 Java ME 模拟器的轻量 OpenAI Chat Completions 兼容客户端。当前版本为 v0.4.1，包含多对话、消息编辑/重新生成、联网搜
> L40: - OpenAI、DeepSeek、Kimi、自定义四个固定档案，Key、模型、端点、思考、多模态、模型缓存和聊天历史彼此隔离。

## 星数曲线

```mermaid
xychart-beta
    title "huayuechenfeng/j2me-llm 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-20 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8e11567246a7` · [字段定义](../../DATASET.md)*
