# FerroxLabs/fuigo

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/FerroxLabs/fuigo) · [官网](https://www.npmjs.com/package/fuigo) · 组织维护

**面向开发者的开源编码 agent：任意模型驱动、终端/CI/ACP 三形态**

Rust 编写的开源编码 agent：读取代码、编辑文件、运行测试，每次改动前请求许可。支持 OpenAI/Anthropic API key、ChatGPT/Grok 订阅、兼容网关及本地 Ollama 等多种模型路由，可在会话中切换。同一引擎提供终端 UI、headless CLI（供脚本与 CI）与 ACP/JSON-RPC agent 服务三种运行方式。内置权限规则、计划模式、默认关闭的内核沙箱（macOS/Linux）、工作区记忆，并支持子代理、MCP、技能与插件扩展。Apache-2.0，npm 安装需 Node.js 20+，Windows 无沙箱。不接受外部 PR。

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

- 任意模型一个工作流：API key、订阅、网关与本地服务器路由，/model 会话内切换
- 一个引擎三种形态：终端 UI、headless CLI、ACP agent（JSON-RPC/WebSocket，Zed 为受支持客户端）
- 默认询问的权限系统、计划模式与默认关闭的 Landlock/Seatbelt 内核沙箱
- 本地工作区记忆（/remember、/flush、/dream），词法检索无需嵌入服务

## 适用场景

- 在终端里让 agent 定位并修复失败的测试
- 在 CI 中无人值守地跑代码审查或测试修复流水线
- 通过 ACP 把 agent 嵌入自己的编辑器或产品
- 用本地模型（如 Ollama）驱动编码工作流

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: It isn't tied to one model company. Bring an OpenAI or Anthropic key, sign in with your ChatGPT subscription, or ru
> L58: - **One engine, three surfaces.** The same runtime behind the full-screen terminal UI, the headless `-p` command fo
> L122: |Route|How it connects|Setup|

## 星数曲线

```mermaid
xychart-beta
    title "FerroxLabs/fuigo 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-27 21 → 2026-12-26 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `63faefcd5321` · [字段定义](../../DATASET.md)*
