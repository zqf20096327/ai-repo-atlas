# Kame696/kame-api-rotation-for-agent-zero

⭐ 31 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · [官网](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · 个人维护

**给 Agent Zero 用户的 API key 轮换插件，避免限流中断**

以 Agent Zero 插件形式提供的 API key 轮换与故障转移工具：把同一提供商的多个 API key 合成一个池，遇到 429、配额耗尽或无响应时按提供商指定的重试延迟切换到下一个健康 key，并支持在候选模型间竞速取最快回复。健康状态按 provider:model 维度记录，重启后可从磁盘恢复；通过设置界面、聊天命令（/kame 系列）与 API Rotation 页面管理，日志中只出现匿名化的 key 指纹。依赖 Agent Zero v1.14+，无需额外安装包。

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

- 多 key 合一池，429 后按提供商 Retry-After 精确休眠并切换
- 60 秒窗口选择负载最低的健康 key，并发调用分散到不同 key
- 延迟/中断的请求同时发给下一个模型或 key，先答先出
- 提供 /kame 命令、事件时间线与匿名 key 指纹日志

## 适用场景

- 用多个免费额度 key 时避免限流打断 agent 运行
- 单个 key 偶发超时或卡顿需要自动重试与换 key
- 多个提供商配置 fallback 模型列表自动接管

## 场景标签

 · 领域:LLM 基础设施/插件

## 证据(README 行号)

> L3: # 🐢⚡ KAME: free API key rotation for Agent Zero. When one key hits its limit, another answers
> L86: |**Needs**|Agent Zero v1.14+ or the V2 line — nothing else, no extra package|
> L119: All your keys, projects and accounts become **one pool** (on Gemini each project brings its own free quota). A `42

## 星数曲线

```mermaid
xychart-beta
    title "Kame696/kame-api-rotation-for-agent-zero 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-26"]
    y-axis "stars" 24 --> 32
    line [25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-27 25 → 2026-12-26 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c21409d3d206` · [字段定义](../../DATASET.md)*
