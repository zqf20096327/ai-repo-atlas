# FerroxLabs/fuigo

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/FerroxLabs/fuigo) · [官网](https://www.npmjs.com/package/fuigo) · 组织维护

**开源编码 agent 运行时：接任意模型，在终端/CI/编辑器中读写代码**

以 Rust 编写、经 npm 分发的编码 agent 引擎：读取代码、编辑文件、运行测试，默认每次修改与命令执行前请求许可。同一运行时以三种形态运行：全屏终端 UI、无 UI 的 headless CLI（脚本/CI 用）、以及供编辑器和应用经 JSON-RPC 驱动的 ACP server（Zed 为支持客户端）。支持 OpenAI/Anthropic API key、ChatGPT/Grok 订阅登录、OpenAI 兼容网关与本地服务器等多种模型路由，会话内可切换模型。内置工作区级本地记忆（默认开启）、子代理、MCP、沙箱（默认关闭）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一引擎三形态：终端 UI、headless CLI、ACP server（JSON-RPC over stdio/WebSocket）
- 多模型路由：API key、ChatGPT/Grok 订阅登录、OpenAI 兼容网关、本地 Ollama 服务器
- 默认询问的权限机制与可选内核沙箱（Linux Landlock / macOS Seatbelt）
- 工作区记忆默认开启，支持 /remember、/flush、/dream 等记忆命令

## 适用场景

- 在终端中让 agent 修复失败测试并补全测试套件
- 在 CI 中以 headless 模式运行代码审查与修复任务
- 将 agent 作为长驻服务嵌入自己的编辑器或应用

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: It isn't tied to one model company. Bring an OpenAI or Anthropic key, sign in with your ChatGPT subscription, or ru
> L45: - **One engine, three surfaces.** The same runtime behind the full-screen terminal UI, the headless `-p` command fo

## 星数曲线

```mermaid
xychart-beta
    title "FerroxLabs/fuigo 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f4e875c79d4d` · [字段定义](../../DATASET.md)*
