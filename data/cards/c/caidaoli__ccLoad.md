# caidaoli/ccLoad

⭐ 452 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/caidaoli/ccLoad) · [官网](https://ccload.xyz) · 个人维护

**自托管 AI API 网关：聚合多上游密钥/订阅，带故障转移与成本追踪**

ccLoad 是部署在自己服务器上的 AI API 网关，将官方 API key、第三方中转与 Codex/Claude 等订阅账号统一为渠道（Channel），客户端只需 ccLoad 地址与 ccLoad token 即可接入，且不接触真实上游密钥。核心机制包括：按模型名称路由、按 key/模型/渠道分级冷却与指数退避的故障转移、Anthropic/OpenAI/Codex/Gemini 协议间转换、每请求日志与成本统计及花费上限。用 Go 编写，单二进制内嵌 SQLite，需设置管理员密码 CCLOAD_PASS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一管理 API key 与订阅账号，客户端只接触 ccLoad token
- 按 key/模型/渠道分级冷却与首字节前故障转移
- Anthropic/OpenAI Chat/Codex Responses/Gemini 协议互相转换
- 成本核算（含缓存读写、长上下文分级）与按渠道/按 token 花费上限

## 适用场景

- 多个 AI 订阅与备用 key 组合，避免 Claude Code/Codex 会话中断
- 团队共享模型访问，为成员分配带预算与并发限制的 token
- 运维多渠道接入，统一查看日志与成本

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Self-hosted AI API gateway for Claude Code, Codex, Gemini, and OpenAI-compatible clients.**
> L20: ccLoad is a gateway you run on your own computer or server. It manages all of those sources, and every client only 
> L191: - **Any client on any upstream**: Anthropic Messages, OpenAI Chat, Codex Responses and Gemini clients can all use 

## 星数曲线

```mermaid
xychart-beta
    title "caidaoli/ccLoad 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 448 --> 456
    line [449, 450, 451, 452, 453, 454, 455, 454, 452, 453, 452, 452]
```

2026-12-02 449 → 2026-12-31 452（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8ccfe49b3df3` · [字段定义](../../DATASET.md)*
