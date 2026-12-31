# mqttsnet/thingprism

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mqttsnet/thingprism) · 组织维护 · 中文 README

**自托管的 AI 账号集中管理器与网关：配额、账号池、代理统一管理**

以 Web UI 与桌面应用形式运行的自托管平台，将 OpenAI、Claude 订阅与多家厂商 API key 汇聚到一处。核心机制：账号按厂商分组展示配额与重置时间，账号池按四种策略选取账号并在错误后冷却，每账号可绑定独立代理与隔离空间；账号以三种方式使用——启动厂商官方命令行工具工作、打开厂商官网聊天、以及以 OpenAI/Anthropic 协议对外提供统一网关。支持团队共享服务器与角色权限，运行仅需 Docker；Docker 镜像不含官方工具，订阅登录需桌面应用。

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

- 账号池四种选取策略、错误冷却与逐条选择原因
- 每账号独立代理出口，代理失效时账号自动暂停
- 统一网关以 OpenAI/Anthropic 协议向其他应用提供账号
- Skills 与 MCP 清单在 Codex、Claude Code 等工具间共享

## 适用场景

- 集中查看多个 AI 订阅与 API key 的剩余配额
- 为命令行编码工具在同一会话中切换账号
- 团队共享一台服务器上的账号池与代理
- 给自己的其他应用提供统一的 AI 网关地址与密钥

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L44: |What for|Let AI do things on your computer: code, documents, files|Ask and talk, as on the vendor's website|Give A
> L74: |**Gateway**|One address and one key for your other apps, speaking the OpenAI and Anthropic protocols, with a fallb

## 星数曲线

```mermaid
xychart-beta
    title "mqttsnet/thingprism 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `70a881d4b4cb` · [字段定义](../../DATASET.md)*
