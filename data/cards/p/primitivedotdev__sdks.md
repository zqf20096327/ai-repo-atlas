# primitivedotdev/sdks

⭐ 14 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/primitivedotdev/sdks) · [官网](https://www.primitive.dev/) · 组织维护

**为 AI agent 提供 email 收发基础设施的 TypeScript SDK 与 CLI**

Primitive 是面向 AI agent 的入站/出站 email 平台，本仓库是其官方 TypeScript/Node.js SDK 与 primitive CLI 的 monorepo，代码从 OpenAPI 规范生成。默认工作流为：接收入站邮件、检查规范化邮件对象、同步执行发送/回复/转发。高级接口包含 webhook 验证与解析、生成的 HTTP API 客户端、Memories 键值操作、原始 MIME 解析等。其他语言用户可直接调用 REST API 或从 OpenAPI 规范自行生成类型化客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 OpenAPI 规范生成的官方 TypeScript/Node.js SDK 与 CLI
- receive/client/send/reply/forward 的默认邮件工作流
- webhook 验证/解析助手与原始 MIME 解析等高级接口
- 提供 Claude 与 ChatGPT 可连接的 MCP server

## 适用场景

- 让 AI agent 通过 SDK 收发和处理邮件
- 为 agent 工作流集成 webhook 与邮件解析
- 用 CLI 管理和调试 Primitive 邮件平台

## 场景标签

 · 领域:AI agent 基础设施/邮件 API

## 证据(README 行号)

> L7: Primitive is an inbound and outbound email platform. The SDK is centered on a
> L92: Everything for building on primitive.dev, the email API for AI agents:

## 星数曲线

```mermaid
xychart-beta
    title "primitivedotdev/sdks 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `35a2c9d1ba69` · [字段定义](../../DATASET.md)*
