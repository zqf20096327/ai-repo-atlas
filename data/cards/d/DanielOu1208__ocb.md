# DanielOu1208/ocb

⭐ 44 · Shell · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DanielOu1208/ocb) · 个人维护

**OpenCode 终端编码代理的非官方 Blood 语言重写版**

ocb 将 OpenCode 的终端应用与服务器重写为单个 Blood 语言程序，面向希望在终端使用编码代理的用户。保留会话标签页、diff、撤销重做、子代理、@ 文件等日常功能，可读取用户已有的 opencode.json、agents、MCP 服务器等配置，通过 API key 接入多家模型服务商或本地模型。定位为实验性质，作者声明不提供支持；仅支持 Apple Silicon Mac 与 macOS 15+，功能尚有缺失（如 Code Mode、多数账号登录）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单个 9 MB 独立程序，无需安装 OpenCode
- 读取已有 opencode.json、agents、skills、MCP 服务器与主题配置
- 支持 Anthropic、OpenAI、Google、OpenRouter、Z.AI 及本地模型
- 自带基准测试数据（内存、启动时间、处理器时间对比）

## 适用场景

- 在终端以更轻量的程序运行 OpenCode 风格的编码代理
- 复用现有 OpenCode 配置、代理与 MCP 服务器
- 在 Apple Silicon Mac 上试验 Blood 语言编写的代理程序

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: ocb is a coding agent for your terminal: OpenCode's terminal app and server, rewritten as one small program in Bloo
> L30: - **Your providers.** Anthropic, OpenAI, Google, OpenRouter, Z.AI and many more with an API key, or local models.

## 星数曲线

```mermaid
xychart-beta
    title "DanielOu1208/ocb 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 36
    line [21, 35, 35]
```

2026-12-31 21 → 2027-01-02 35（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5c51dc9e224b` · [字段定义](../../DATASET.md)*
