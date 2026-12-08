# commandoperator/cmdop-djangocfg

⭐ 23 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/commandoperator/cmdop-djangocfg) · [官网](https://djangocfg.cmdop.ai) · 组织维护

**Django SaaS 开发栈脚手架：一条命令启动 Docker 工作区**

提供 SaaS 产品起步环境的开发框架：Django API、Next.js 应用与账户中心、Storybook 共享 UI，以及可运行它们的 Docker 工作区。核心是一个可复用 Python 库，含类型化 Pydantic 配置、内置应用（账户/OTP/TOTP/邮件/分析/支付等）与 DRF/OpenAPI 多语言客户端生成。Docker 工作区经 CMDOP 准入后，AI agent 可通过 MCP 或 SDK 连入该检出执行编辑与测试；库本身可脱离 Docker、参考应用与 CMDOP 使用。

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

- 类型化 Pydantic 配置、启动时校验与环境感知设置
- OpenAPI 契约生成 TypeScript/Python/Go/Rust/Swift/Protobuf 客户端
- LLM 服务模块：经配置的 provider 提供文本、视觉、OCR/图像生成，带缓存与成本跟踪
- CMDOP Docker 工作区支持 AI agent 经 MCP/SDK 接入远程开发主机

## 适用场景

- 一条命令拉起含前后端与 Storybook 的 SaaS 开发环境
- 让 AI agent 在远程开发服务器的代码检出中编辑并跑测试
- 用内置应用快速搭建账户、支付、通知等常见 SaaS 模块
- 从 DRF 接口生成多语言类型化 API 客户端

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L31:  The library works without Docker, the reference app or CMDOP.
> L85: |LLM Services|Add text, vision and OCR or image generation through a configured provider, with caching and cost tra
> L19: Django CFG gives you a working starting point for a SaaS product: a Django API,

## 星数曲线

```mermaid
xychart-beta
    title "commandoperator/cmdop-djangocfg 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-02 23 → 2026-12-08 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `66a452b65075` · [字段定义](../../DATASET.md)*
