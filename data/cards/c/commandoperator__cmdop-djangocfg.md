# commandoperator/cmdop-djangocfg

⭐ 23 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/commandoperator/cmdop-djangocfg) · [官网](https://djangocfg.cmdop.ai) · 组织维护

**一条命令启动 SaaS 开发栈的 Django 配置框架**

Django CFG 是可复用的 Python 库，提供类型化 Pydantic 配置、内置 Django 应用（账户/TOTP/邮件/分析/健康检查）、DRF+OpenAPI 多语言客户端生成，以及 Docker 组合的 Next.js 与 Storybook 开发工作区；可选通过 CMDOP 准入让 AI agent 经 MCP/SDK 在该 checkout 中编辑代码并运行测试。库本体不依赖 Docker 或 CMDOP；需 Python 3.12/3.13 与 Django 6.1 系列即可安装使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化配置与启动时校验，内置账户、TOTP、邮件等 Django 应用
- 从 OpenAPI 契约生成 TypeScript/Python/Go/Rust/Swift/Protobuf 客户端
- 可选 CMDOP 工作区：AI agent 经 MCP/SDK 接入开发机操作代码
- LLM Services 模块支持文本、视觉、OCR/图像生成，带缓存与成本追踪

## 适用场景

- 快速搭建带管理后台与支付集成的 Django SaaS 后端
- 前后端共享 OpenAPI 契约并自动生成多语言客户端
- 把开发环境跑在 Linux 服务器上，通过 SSH 隧道在本地浏览器访问
- 授权 AI agent 在服务端 checkout 中改代码并跑测试

## 场景标签

 · 领域:Web 开发框架/开发工具

## 证据(README 行号)

> L39: 2. **A lean Django app.** Django CFG is a reusable Python library for validated
> L85: |LLM Services|Add text, vision and OCR or image generation through a configured provider, with caching and cost tra
> L35: 1. **A container your AI can work in.** Quickstart starts the CMDOP workspace

## 星数曲线

```mermaid
xychart-beta
    title "commandoperator/cmdop-djangocfg 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-29"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-02 23 → 2026-12-29 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1c455b58a9e6` · [字段定义](../../DATASET.md)*
