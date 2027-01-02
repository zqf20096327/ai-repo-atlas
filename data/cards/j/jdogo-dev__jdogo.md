# jdogo-dev/jdogo

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jdogo-dev/jdogo) · [官网](https://jdogo.dev) · 组织维护

**面向 LLM/MCP 管线的无损 JSON 兼容紧凑数据格式**

JDogo 是一种通过表头只写一次键名、列压缩与增量编码来减少重复标点的数据格式，任何合法 JSON 也是合法 JDogo，解码器同时接受两者，200 个边界用例全部无损往返。提供 11 种语言的 SDK（pip/npm/Maven/cargo 等）、ask() 本地精确计数与 FastAPI/Express/Spring Boot 中间件，以及 npx 即用的 MCP 代理，用于削减发送给模型的提示 token 与服务间传输字节。不适用于单个小对象和模型结构化输出场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意合法 JSON 均为合法 JDogo，可逐端点渐进采用
- MCP 代理 npx -y @jdogo/mcp-proxy 无需改代码接入 Claude Code/Cursor 等客户端
- ask() 基于模式卡在本地计算计数/汇总并二次校验
- 11 种语言 SDK 实现 Spec 2.3.2 并交叉模糊测试

## 适用场景

- 把表格数据编码后发给 LLM 以减少提示 token
- 在 MCP 服务器前挂代理压缩工具返回的大表
- 服务间传输用更小的线格式替代压缩 JSON
- 对模型返回的数据行做精确计数与汇总

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L16:  A compact, lossless, JSON-compatible data format for LLMs, MCP agents, and high-transfer services—byte-identical a
> L38: - **Zero-code for agents:** put `npx -y @jdogo/mcp-proxy` in front of an MCP server. With the data in one message, 

## 星数曲线

```mermaid
xychart-beta
    title "jdogo-dev/jdogo 星数(近 2 点)"
    x-axis ["2026-12-24", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4431969f3a30` · [字段定义](../../DATASET.md)*
