# dotnet/dev-proxy

⭐ 861 · C# · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dotnet/dev-proxy) · [官网](https://aka.ms/devproxy) · 组织维护

**命令行 API 模拟器：不改代码模拟 API 错误、限流与慢响应**

跨平台命令行工具，通过拦截网络请求模拟 API 错误、限流、慢响应与故障，无需修改应用代码，适用于任意语言、框架和 API。内置预设配置（如 GitHub、OpenAI、Anthropic、Microsoft Graph 的限流模拟），可快速搭建 mock API，支持通过 GitHub Actions 在 CI/CD 中自动化韧性测试。AI 相关功能包括：将 OpenAI 兼容请求路由到本地语言模型并模拟 LLM 失败，以及提供 MCP server 供 AI 编码代理用自然语言配置。提供 winget/brew/脚本/npm 等多种安装方式，首次运行需信任其 HTTPS 证书。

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

- 拦截网络请求模拟 API 错误、限流与慢响应，不改应用代码
- 将 OpenAI 兼容请求路由到本地语言模型并模拟 LLM 失败
- 提供 MCP server，支持 AI 编码代理用自然语言配置
- 内置 GitHub/OpenAI/Anthropic/Microsoft Graph 等限流模拟预设

## 适用场景

- 测试应用对 API 报错、限流、慢响应的处理是否健壮
- 不写代码快速搭建 mock API 供前端开发使用
- 在 CI/CD 流水线中自动化故障注入与韧性测试
- 开发 AI 应用时不消耗 token 地模拟 LLM 失败场景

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
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-23"]
    y-axis "stars" 848 --> 862
    line [849, 851, 852, 855, 857, 858, 859, 860, 861, 861]
```

2026-11-24 849 → 2026-12-23 861（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d96a5a8652d2` · [字段定义](../../DATASET.md)*
