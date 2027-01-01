# Kame696/kame-api-rotation-for-hermes

⭐ 12 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Kame696/kame-api-rotation-for-hermes) · [官网](https://github.com/Kame696/kame-api-rotation-for-hermes) · 个人维护

**Hermes Agent 的免费 API 密钥轮换插件**

以 Hermes 插件形式提供的 API key 轮换工具：用户将多个 key 与多个模型配置为一个池，当某个 key 达到限额、模型过载或响应缓慢时自动切换到下一个。机制包括基于错误信息读取的健康 key 选择、竞速式并发请求（先返回者胜出）、按 provider 要求的 key 休眠等待。密钥仅在界面显示为短代码，本地存储，无独立服务器与遥测。通过 Hermes Market 或 hermes plugins 命令安装，用 /kame 命令查看状态。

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

- 多 key 多模型聚合为一个池，限额/过载/慢响应时自动切换
- 读取错误本身而非 provider 名称来判断切换策略
- 竞速式并发请求，先返回者胜出，可关闭 Save requests
- 密钥不落屏不落日志，无独立服务器与遥测

## 适用场景

- 使用多个免费 key 时避免达到限额后 agent 中断
- 为单条不稳定的 key 增加第二次尝试
- 在多个模型或 provider 之间做故障转移

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **KAME keeps it going.** Give it several keys and models, and it changes between them by itself. It is free, runs i
> L39:  How a request goes and comes back. Your agent asks and KAME picks the healthiest key. If it answers in time, you g

## 星数曲线

```mermaid
xychart-beta
    title "Kame696/kame-api-rotation-for-hermes 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-28 12 → 2027-01-01 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f789b769c428` · [字段定义](../../DATASET.md)*
