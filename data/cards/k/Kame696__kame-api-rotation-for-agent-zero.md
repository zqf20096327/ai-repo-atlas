# Kame696/kame-api-rotation-for-agent-zero

⭐ 31 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · [官网](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · 个人维护

**给 Agent Zero 用的 API 密钥轮换插件，聚合多密钥池**

以 Agent Zero 插件形式提供的免费开源 API 密钥轮换工具：把多个密钥、项目、账号聚合为一个池，遇 429/配额耗尽/慢响应时按健康度切换密钥或回退模型。机制包括 60 秒窗口的最少负载选择、按 provider 声明的 retryDelay 休眠、竞速重发（约 2×/3× 超时触发备用密钥与下一模型）、身份感知健康记录、重启后保留密钥健康状态，并提供 API Rotation 页面与 /kame 系列命令查看状态。要求 Agent Zero v1.14+，无需额外配置与依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多密钥聚合为单池，429 时立即切换到下一个健康密钥
- 竞速机制：迟到/中断/静默的回复会在其他密钥或下一模型上重发
- 按 provider 返回的 retryDelay/Retry-After 精确休眠，最长锁定 1 小时
- 提供 API Rotation 监控页、轮换状态 chip 与 /kame 命令族

## 适用场景

- 多个免费密钥/项目额度聚合供 Agent Zero 持续调用
- 规避单个密钥的速率限制导致 agent 中断
- 为多模型配置回退列表并监控每个密钥的配额状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: KAME puts many API keys and models into one pool, so rate limits and quota errors never stop your agent. Free, zero
> L152: |🤝 **Delegated execution**|Agent Zero makes the call; KAME picks the key and binds to A0's model layer by shape, s

## 星数曲线

```mermaid
xychart-beta
    title "Kame696/kame-api-rotation-for-agent-zero 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-20"]
    y-axis "stars" 23 --> 32
    line [24, 25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-21 24 → 2026-12-20 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `695e5ec2cf59` · [字段定义](../../DATASET.md)*
