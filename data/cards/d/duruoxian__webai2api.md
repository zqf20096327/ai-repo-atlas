# duruoxian/webai2api

⭐ 23 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/duruoxian/webai2api) · [官网](https://github.com/duruoxian/webai2api/releases/latest) · 个人维护 · 中文 README

**把 DeepSeek/智谱/Kimi/通义网页版转成 OpenAI 兼容 API**

该项目将多家 AI 网页版账号接入为 OpenAI / Anthropic 兼容 API，提供两种形态：Magpie 插件（含自动下载校验的 sidecar，无需安装 Python）与 Windows x64 独立桌面程序（双击运行，本机面板默认 127.0.0.1:8800）。支持多账号、多 API Key、用量统计及流式与工具调用适配。模型按注册的单一供应商 webai2api 自动路由到对应平台账号；平台额度与可用性以用户实际账号为准。许可限定为个人学习和本地自用，桌面包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一供应商 webai2api 按模型自动选择对应平台账号
- 支持多账号、多 API Key、用量统计
- 提供 OpenAI / Anthropic 兼容端点，支持流式与工具调用
- 桌面版本地面板管理账号、Key 与接入配置

## 适用场景

- 在 Magpie 的 Agent 页直接选用各平台网页版模型对话
- 让 OpenAI 兼容客户端或 Claude Code 通过本机端点调用网页版模型
- 在本地面板统一管理多个网页版账号与 API Key

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: 把 AI 网页账号接到 Magpie，或作为独立桌面程序提供 OpenAI / Anthropic 兼容 API。
> L68: - **能力：**支持多账号、多 API Key、用量统计，以及 OpenAI / Anthropic 流式与工具调用适配；实际功能受平台、模型和账号限制。

## 星数曲线

```mermaid
xychart-beta
    title "duruoxian/webai2api 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 24
    line [12, 13, 14, 15, 16, 17, 18, 20, 22, 23, 23]
```

2026-12-03 12 → 2027-01-02 23（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b5fd764f9462` · [字段定义](../../DATASET.md)*
