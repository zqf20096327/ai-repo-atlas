# gadlus/letronna

⭐ 28 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gadlus/letronna) · [官网](https://letronna.ai) · 组织维护

**带自有云与加密钱包的 Rust agent：输入提示，产出可访问的在线链接**

Letronna 是一个以 Rust 编写的 agent：可在本地或 Letronna Cloud 上构建 web 应用并把结果部署为在线链接，通过内置加密钱包按 x402 支付所需 API 费用。以 GPUI 桌面应用、终端应用交付，桌面与终端共享同一 Rust 核心，宣称冷启动 7.65 ms、闲置 9.5 MB。支持文件/shell/浏览器/图像等工具、子代理与计划任务、本地 GGUF 模型离线运行，可接入 OpenAI、Anthropic、Gemini、Ollama 等多种模型来源，扩展机制包括 MCP、插件、skills 与 hooks。手机应用标注即将推出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务在本地或 Letronna Cloud 运行，结果部署为在线链接，支持云端后台继续与推送分支/开 PR
- 内置开源加密钱包，经 x402 为 API 付费；每条回答显示 token 与成本
- 支持本地模型：按硬件选型、下载校验、GPU 离线推理，可从 Hugging Face 添加任意 GGUF
- 扩展机制覆盖 MCP（stdio/HTTP）、JavaScript/Python 插件、skills、hooks 与 ACP 编辑器接入

## 适用场景

- 用一句提示生成并部署一个 web 应用，得到可分享的在线链接
- 在本地 GPU 上离线运行 agent，不依赖外部网络
- 通过 GitHub 仓库会话让 agent 自动推送分支并开 pull request
- 按计划定时执行 agent 例行任务并接入 OAuth 连接器

## 场景标签

`推理引擎` `模型量化` `编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L18: Letronna is an agent with its own cloud and wallet. It builds on your computer or in Letronna Cloud, hosts the resu
> L44: - Hosted models on your Letronna account (frontier models at 70% off, see pricing), your ChatGPT or Claude plan, Op

## 星数曲线

```mermaid
xychart-beta
    title "gadlus/letronna 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-21", "2026-12-27", "2027-01-01"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-12-03 26 → 2027-01-01 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `77aff98b967e` · [字段定义](../../DATASET.md)*
