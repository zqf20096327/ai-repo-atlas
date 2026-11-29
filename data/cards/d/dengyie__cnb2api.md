# dengyie/cnb2api

⭐ 103 · JavaScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/dengyie/cnb2api) · [官网](https://github.com/dengyie/cnb2api#readme) · 个人维护 · 中文 README

**把 CNB 云工作区模型桥接为 OpenAI/Anthropic 兼容 API 的自托管网关**

运行于 CNB 云开发工作区的代理网关，将工作区内网锁定的补全流转换为 OpenAI `/v1/chat/completions` 与 Anthropic `/v1/messages` 双协议端点。核心机制包括：使用 CNB 管道签发的临时 `CNB_TOKEN` 认证、出站请求改写（billing header 中和、角色归一化、11128 错误回退重试链）、流式 tool_calls 增量重组、从补全响应中自动嗅探模型标识、双看门狗自愈与子域名动态注册，以及 `cnb2api-quota` CLI 配额仪表盘。零 npm 运行时依赖，需 Node.js 22+，部署方式为在 CNB 上 fork 私有仓库后启动云工作区。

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

- OpenAI 与 Anthropic 双协议端点，含双向转换与 usage 跟踪
- 流式/非流式 tool_calls 透传与增量 JSON 参数重组
- 双看门狗自愈：内部 cron 检活 + 外部看门狗 + 子域名注册更新 Nginx upstream
- 内置 `cnb2api-quota` CLI 与 `/usage` 端点展示额度

## 适用场景

- 在 Claude Code 等客户端中通过 Anthropic 协议调用 CNB 工作区内的模型
- 为已有 OpenAI 兼容客户端提供自托管代理端点
- 通过 CLI 或 `/usage` 监控组织 AI Credits 与算力配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Production-Ready Dual-Protocol Gateway Bridging CNB Cloud Models into OpenAI & Anthropic Claude APIs**
> L14:  Converts intranet-locked DeepSeek completion streams into production-grade OpenAI and Anthropic Claude APIs with z
> L37: |**Dual-Protocol Engine**|OpenAI + Anthropic Claude compatibility|Maps `/v1/chat/completions` and `/v1/messages` wi

## 星数曲线

```mermaid
xychart-beta
    title "dengyie/cnb2api 星数(近 14 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-28", "2026-11-29"]
    y-axis "stars" 78 --> 105
    line [82, 86, 87, 89, 90, 92, 80, 98, 100, 101, 100, 102, 103, 103]
```

2026-10-27 82 → 2026-11-29 103（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `2cfd4d8c4e55` · [字段定义](../../DATASET.md)*
