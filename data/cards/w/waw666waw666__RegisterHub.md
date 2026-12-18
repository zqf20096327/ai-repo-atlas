# waw666waw666/RegisterHub

⭐ 513 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/waw666waw666/RegisterHub) · [官网](https://waw666waw666.github.io/registerhub-demo/) · 个人维护 · 中文 README

**账号自动化注册框架，内置 AI Agent 自动编写新站适配器**

基于 Playwright 与纯 Python 标准库的账号生命周期自动化框架，提供零依赖的 Web Studio 工作台（:18886）、内置加密邮箱池与代理池、OpenCV 离线滑块求解与混合取票。内置流式 AI Agent 支持 OpenAI/Anthropic 兼容 API，可自动探测目标站点协议、编写适配器、试跑与核验；也内置 AGENTS.md/CLAUDE.md 供 Cursor、Claude Code 等外部 AI IDE 完成环境配置与新站开发。Apache 2.0 开源社区版为单线程串行执行，多并发调度、无人值守补货等能力归属商业版 AutoRegister Pro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置流式 AI Agent，支持 OpenAI Chat / Anthropic Messages / OpenAI Responses 三协议 SSE 输出与 23 项实战工具
- 内置加密邮箱池（Outlook OAuth2/iCloud/IMAP）与代理池（静态/动态住宅/API 提取源，含 IP 纯净度打分）
- 零 Docker、零 Node.js，纯 Python 标准库驱动，双击脚本即可启动 Web 工作台
- 真机过盾取票（Turnstile/reCAPTCHA/CF 5 秒盾）后切回纯协议提交的混合取票链路

## 适用场景

- 在授权环境下批量验证注册表单与账号生命周期流程
- 用 AI 对话让 Agent 自动探测新站点并生成注册适配器
- 管理注册所需的邮箱接码池与住宅代理池

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39: 传统自动化脚本往往只有命令行黑框、硬绑死单个网站、或者强依赖一整套 Docker / 第三方收费打码接码平台。**RegisterHub 开源社区版** 把整套生产级工作台做成**零 Docker、零 Node.js、纯 Pyth
> L46: - **真能自主跑通新站的内置流式 AI Agent**：
> L220: 2. **合规与免责说明**：本项目定位为**授权环境下的自动化流程测试、表单生命周期验证与 Web 工程研究工具**。严禁用于任何未授权批量注册、撞库或商业风控破坏，完整法律声明请参阅 DISCLAIMER.zh.md / D

## 星数曲线

```mermaid
xychart-beta
    title "waw666waw666/RegisterHub 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 378 --> 525
    line [390, 400, 411, 417, 423, 434, 441, 450, 458, 459, 460, 466, 482, 487, 496, 500, 503, 508, 509, 513]
```

2026-11-26 390 → 2026-12-18 513（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4ba43861b937` · [字段定义](../../DATASET.md)*
