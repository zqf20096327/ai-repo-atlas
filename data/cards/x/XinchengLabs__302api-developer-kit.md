# XinchengLabs/302api-developer-kit

⭐ 111 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/XinchengLabs/302api-developer-kit) · [官网](https://302api.com) · 组织维护 · 中文 README

**给接入 302API 的开发者提供示例、客户端配置与账单验算**

302API 的开发者资料包：通过一个 API Key 以 OpenAI 兼容或 Anthropic 原生协议调用 Claude、GPT、Gemini 等模型。仓库包含零依赖的接入自检脚本、十余个可直接运行的 Python/Node.js/cURL 示例（对话、流式、工具调用、视觉、文生图、缓存计费）、Claude Code/Codex CLI/Cline/Cherry Studio 等客户端的现成配置，以及按公开价格逐笔核对扣费的离线账单验算器（纯标准库，附 69 项单元测试）。真实调用示例会产生少量费用；不含服务端计费实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖 tools/doctor.py 一键自检 Key、鉴权并列出可用模型与单价
- Python/Node.js/cURL 十余个可运行示例，覆盖工具调用、视觉、文生图
- 离线账单验算器覆盖缓存、长上下文倍率、分时价格，附 69 项单元测试
- Claude Code、Codex CLI、Cline、Cherry Studio、DSH 的现成接入配置

## 适用场景

- 用现有 OpenAI/Anthropic SDK 改地址和 Key 接入 302API
- 逐笔核对控制台扣费与公开价格公式是否一致
- 为编程客户端快速配置模型通道

## 场景标签

 · 领域:LLM 基础设施/开发者工具

## 证据(README 行号)

> L8: **一个 Key 调用 Claude、GPT、Gemini 官方模型的开源接入工具包。** 一条命令自检接入，十余个可直接运行的示例，主流 AI 编程工具的现成配置，以及能逐笔核对账单的本地验算器。
> L17: |**两种原生协议**|OpenAI 兼容（`/v1/chat/completions`、`/v1/responses`）与 Anthropic 原生（`/v1/messages`）同时支持，现有 SDK 改地址和 Key 即可|
> L121: tools/doctor.py          一键接入自检（标准库，零依赖）

## 星数曲线

```mermaid
xychart-beta
    title "XinchengLabs/302api-developer-kit 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-11-29"]
    y-axis "stars" 110 --> 112
    line [111, 111]
```

2026-11-22 111 → 2026-11-29 111（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9452462e0142` · [字段定义](../../DATASET.md)*
