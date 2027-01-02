# lemconn/openlynx

⭐ 199 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lemconn/openlynx) · 个人维护 · 中文 README

**自托管 LLM 与 MCP 网关：让各类客户端接入任意模型提供商**

以单一二进制运行的自托管 LLM 与 MCP 网关，内置管理 API 与 Web 控制台，共用 127.0.0.1:19530 端口，配置与请求日志存于本地 SQLite。接受 OpenAI Chat Completions、Anthropic Messages、Gemini 等多协议客户端请求，上游协议不同则做协议转换；内置 Anthropic、DeepSeek、Google、OpenAI 提供商，也可添加自定义上游。支持 YAML 配置或命令行服务单模型，后台运行与自升级，MCP 服务以工具白名单形式暴露。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议接入与协议转换（OpenAI/Anthropic/Gemini 格式互转）
- 网关、管理 API 与 Web 控制台一体化，数据存本地 SQLite
- MCP 网关：服务暴露于 /mcp/{id}，带工具白名单
- 三种运行方式：控制台、YAML 配置、命令行服务单模型

## 适用场景

- 让 Claude Code、Gemini CLI 等客户端接入其他模型提供商
- 统一管理多个模型上游与客户端密钥
- 本地托管 MCP 服务并控制可调用工具

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8:  A lightweight, self-hosted LLM and MCP gateway.
> L18: - **Multi-protocol clients.** Accepts OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Gemini generat

## 星数曲线

```mermaid
xychart-beta
    title "lemconn/openlynx 星数(近 3 点)"
    x-axis ["2026-12-09", "2027-01-01", "2027-01-02"]
    y-axis "stars" 198 --> 201
    line [200, 199, 199]
```

2026-12-09 200 → 2027-01-02 199（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6488330c8fe6` · [字段定义](../../DATASET.md)*
