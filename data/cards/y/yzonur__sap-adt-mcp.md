# yzonur/sap-adt-mcp

⭐ 22 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yzonur/sap-adt-mcp) · [官网](https://github.com/yzonur/claude-for-abap) · 个人维护

**让 Claude 经 ADT 直接读写 SAP ABAP 系统的 MCP 服务器**

以 Node.js 运行的 MCP 服务器，将 SAP 系统的 ADT HTTP API 封装为 50+ 个工具，供 Claude 等 MCP 客户端读取源码、搜索仓库、运行语法检查与单元测试、执行 ATC、跨系统 diff、编辑并激活 ABAP 对象；无需在 SAP 侧安装任何附加组件。提供 readOnly 保护、写操作 JSONL 审计日志、只读结果缓存、自签名证书选项，以及默认开启的可关闭的脱敏错误上报。面向需要在对话或 Agent 流程中操作 SAP 系统的 ABAP 开发者。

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

- 50+ 围绕 ADT 端点的工具，含调试器、传输、CDS 预览等类别
- readOnly 模式阻断全部写方法，写操作写入本地 JSONL 审计日志
- 多系统配置，支持跨系统比较源码与传输
- 只读工具结果按 60 秒 TTL 缓存，写操作后清空缓存

## 适用场景

- 在聊天窗口中让 AI 读取和修改 SAP ABAP 代码
- 让 Agent 对 SAP 对象跑语法检查与单元测试
- 在 DEV/QAS/PRD 之间比较同一对象的差异

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > **MCP server giving Claude (and any MCP-compatible client) live access to SAP systems via ADT.**
> L21: system. This server speaks ADT on behalf of the agent so the agent can do real

## 星数曲线

```mermaid
xychart-beta
    title "yzonur/sap-adt-mcp 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0aee159c5161` · [字段定义](../../DATASET.md)*
