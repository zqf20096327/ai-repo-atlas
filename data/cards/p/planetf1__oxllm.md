# planetf1/oxllm

⭐ 15 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/planetf1/oxllm) · 个人维护

**资源受限设备上的 Rust LLM 路由网关，兼容 OpenAI/Anthropic 接口**

用 Rust 编写的 LLM 自适应路由网关，暴露 OpenAI 与 Anthropic 兼容接口，将请求代理到分层回退的提供商池，内置速率限制检测、熔断器、指数退避与按优先级级联的故障转移。全程内存运行、零本地磁盘持久化，stripped 二进制约 2.6 MB、空闲内存约 14 MB，面向 OpenWrt 路由器等边缘设备、开发者工作站与后台守护进程。支持配置热重载（文件监听/POST /reload/SIGHUP）、会话亲和、模型别名、本地统计面板与 OTel 遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 双格式路由，支持 SSE 流式与会话亲和
- 自适应熔断器与分层故障转移（429 冷却、5xx 重试、优先级链）
- 内存运行零磁盘依赖，二进制约 2.6 MB、空闲内存约 14 MB
- 配置热重载（文件监听、/reload、SIGHUP）与 W3C trace 透传

## 适用场景

- 在 OpenWrt 路由器等边缘设备上运行本地 LLM 代理
- 为多个 LLM 提供商配置回退池，自动应对速率限制
- 让未修改的 OpenAI/Anthropic 客户端指向本地网关
- 通过 /status 与 oxllm tail 查看请求延迟与提供商状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: `oxllm` (Oxide LLM Proxy) is an ultra-minimalist, high-resilience adaptive routing LLM gateway written in Rust. It e
> L10: Built to operate entirely in memory with zero local disk persistence, `oxllm` is optimized for resource-constrained

## 星数曲线

```mermaid
xychart-beta
    title "planetf1/oxllm 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `352fa4c87a96` · [字段定义](../../DATASET.md)*
