# beelzebub-labs/beelzebub

⭐ 2,291 · Go · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/beelzebub-labs/beelzebub) · [官网](https://docs.beelzebub.ai) · 组织维护 · 中文 README

**给安全团队提供可配置欺骗诱饵框架，可用 LLM 生成诱饵响应**

Go 编写的开源欺骗框架：通过 YAML 定义诱饵服务、路由与响应规则，支持静态处理器或 LLM 驱动的自适应响应，并以可信 Go 插件扩展运行时。协议覆盖 SSH、HTTP、TCP、TELNET 与 MCP（含面向 agent 的诱饵工具）。事件输出到日志、RabbitMQ 或 Prometheus 指标，可独立运行或接入 Beelzebub Platform。部署方式为本地二进制、Docker Compose 或 Kubernetes/Helm；LLM 响应需另行配置 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 定义 18 个示例诱饵配置，覆盖远程访问、Web、数据库、IoT 等类别
- LLM 驱动的响应可在固定命令集之外维持交互（需配置 provider）
- MCP 诱饵工具可暴露可疑调用并提供 prompt-injection 证据
- 事件输出支持日志、RabbitMQ、Platform 上报与 Prometheus 指标

## 适用场景

- 在隔离实验主机上部署诱饵服务观察攻击行为
- 为 agent 测试提供 MCP 诱饵工具以收集 prompt-injection 证据
- 将诱饵交互事件接入 RabbitMQ 或 Prometheus 的安全工作流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L23: - **Deploy decoys that fit your environment.** Define services, routes, and response rules in YAML. Use static hand
> L39: The framework supports **SSH, HTTP, TCP, TELNET, and MCP**. MCP decoys expose bait tools that make suspicious invoc

## 星数曲线

```mermaid
xychart-beta
    title "beelzebub-labs/beelzebub 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2231 --> 2296
    line [2236, 2237, 2238, 2242, 2243, 2248, 2254, 2253, 2254, 2253, 2255, 2259, 2262, 2263, 2265, 2268, 2272, 2281, 2284, 2286, 2287, 2291, 2291]
```

2026-11-12 2,236 → 2026-12-11 2,291（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `f54838194594` · [字段定义](../../DATASET.md)*
