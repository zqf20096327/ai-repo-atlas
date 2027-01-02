# bitrouter/bitrouter

⭐ 248 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/bitrouter/bitrouter) · [官网](https://bitrouter.ai) · 组织维护

**统一的 LLM 推理网关与路由器，供开发者接入多提供商**

用 Rust 编写的推理网关与路由器：运行一个网关服务，向现有客户端暴露 OpenAI Chat Completions、Responses 与 Anthropic Messages 三种协议端点，支持跨协议路由、按优先级的提供商回退，以及以文件形式保存、显式发布路由策略。凭 API key 或订阅登录接入提供商，自带 CLI 请求工具与模型目录；可选集成上游 MCP 服务器与独立的 BRO 本地 harness。通过 GitHub Releases 安装器或 cargo 源码构建运行。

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

- OpenAI 与 Anthropic 协议兼容的单一网关端点
- 跨协议路由与基于优先级的提供商回退
- 路由策略保存在用户文件中，需显式发布激活
- 提供 Agent Skill 辅助安装与配置

## 适用场景

- 为已有 OpenAI/Anthropic SDK 客户端统一接入多个模型提供商
- 按成本与优先级配置提供商回退策略
- 在本地搭建带可审查路由策略的推理网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: **OpenAI- and Anthropic-compatible inference gateway & router.**
> L10: Run one gateway for your models and providers. Connect existing clients through
> L97: - **OpenAI and Anthropic compatibility** — expose Chat Completions, Responses,

## 星数曲线

```mermaid
xychart-beta
    title "bitrouter/bitrouter 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 241 --> 249
    line [242, 243, 244, 246, 245, 247, 248, 248]
```

2026-12-03 242 → 2027-01-02 248（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e37a354d1b13` · [字段定义](../../DATASET.md)*
