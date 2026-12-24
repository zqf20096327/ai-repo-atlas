# dotnet/dev-proxy

⭐ 861 · C# · MIT · 推送 2026-12-23 · [GitHub](https://github.com/dotnet/dev-proxy) · [官网](https://aka.ms/devproxy) · 组织维护

**命令行 API 模拟器：不改代码测试应用对错误限流慢响应的处理**

Dev Proxy 是一个命令行 API 模拟器，通过拦截网络请求模拟 API 错误、限流与慢响应，应用无需改动代码，适用于任何语言、框架和 API。内置 Mock API 快速搭建、CI/CD 弹性测试（devproxy run）、GitHub/OpenAI/Anthropic/Microsoft Graph 等预设配置。针对 AI 场景：可将 OpenAI 兼容请求路由到本地语言模型并模拟 LLM 故障；提供 MCP server 供 AI 编码代理用自然语言配置，并通过 gh skill install 向 GitHub Copilot/Claude Code/OpenAI Codex 安装 agent skill。提供 winget/brew/脚本/npm 等多平台安装方式，首次使用需信任证书以拦截 HTTPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截网络请求模拟 API 错误、限流、慢响应，不改应用代码
- 将 OpenAI 兼容请求路由到本地语言模型并模拟 LLM 故障，不消耗 token
- MCP server 支持用自然语言配置，agent skill 可装给 Copilot/Claude Code/Codex
- 提供 GitHub、OpenAI、Anthropic、Microsoft Graph 限流预设与 CI/CD 集成

## 适用场景

- 测试我的应用在 API 报错或被限流时是否丢用户数据
- 在 CI/CD 流水线里自动做弹性测试
- 不花 token 地测试我的 AI 应用对 LLM 故障的处理
- 让编码代理帮我快速配置模拟 API

## 场景标签

 · 领域:开发者工具/API 测试

## 证据(README 行号)

> L16: Dev Proxy is an API simulator that helps you test how your app handles errors, throttling, and slow responses, with
> L30: - **Test your AI apps** by routing OpenAI-compatible requests to a local language model and simulating LLM failures
> L32: - **Configure Dev Proxy in plain English** using the Dev Proxy MCP server with your AI coding agent, so that you ca

## 星数曲线

```mermaid
xychart-beta
    title "dotnet/dev-proxy 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-24"]
    y-axis "stars" 848 --> 862
    line [849, 851, 852, 855, 857, 858, 859, 860, 861, 861]
```

2026-11-25 849 → 2026-12-24 861（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `6e1d6af5ce70` · [字段定义](../../DATASET.md)*
