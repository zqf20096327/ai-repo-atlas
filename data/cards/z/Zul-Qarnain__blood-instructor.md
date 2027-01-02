# Zul-Qarnain/blood-instructor

⭐ 3 · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Zul-Qarnain/blood-instructor) · [官网](https://zul-qarnain.github.io/blood-instructor/) · 个人维护

**为 Blood 语言 agent 提供带校验重试的 LLM 结构化抽取库**

Blood 语言编写的环境中的结构化抽取库：定义 schema 后调用 OpenAI 兼容端点、Anthropic 或 Gemini 协议的模型，对返回 JSON 做路径级校验，失败时携带精确错误重新请求直至通过或重试耗尽。支持 union/map 等复合类型、默认值填充、四种强制输出模式、token 预算、LRU 缓存、图像输入与离线 Fake transport 测试。依赖 Blood 0.0.28（pre-alpha，TLS 未审计），尚无真实密钥的在线端点实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 带路径的批量校验与精确错误回喂的一次性修复重试循环
- 同一 extract 接口覆盖 OpenAI 兼容、Anthropic、Gemini 三类协议
- schema 在调用模型前快速检查，坏 schema 不消耗 token
- Model.Fake 与 HTTP stub 支持无网络、无 API key 的 80 项测试

## 适用场景

- 把聊天消息抽取成符合自定义 schema 的字段数据
- 为 LLM agent 管线提供可校验、可重试的结构化输出
- 离线编写和回归测试依赖 LLM 输出的代码

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Structured extraction for LLM agents in Blood.**
> L23: **The problem:** an LLM replies with messy text, but your app needs

## 星数曲线

```mermaid
xychart-beta
    title "Zul-Qarnain/blood-instructor 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e25b96204441` · [字段定义](../../DATASET.md)*
