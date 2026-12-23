# lordraiden/dsh-mistral-pro

⭐ 4 · JavaScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/lordraiden/dsh-mistral-pro) · 个人维护 · 中文 README

**为 DSH 接入 Mistral 订阅的插件：多账号切换与用量面板**

DeepSeek Harness（DSH）的模型提供方插件，注册 `mistral-pro` 路由接入 Mistral 的 Vibe/Team 订阅与按量 API。提供 19 个内置模型目录（可从 `/v1/models` 实时刷新、逐模型覆盖上下文窗口与推理档位）、多账号按序故障切换（首个流式输出前切换、失败账号冷却 300 秒）、提示词缓存键调优与命中率统计，以及侧边栏用量卡片和统计面板。要求 DSH ≥0.2.1-rc.5、Node 22/24。README 提示在官方 Vibe CLI 之外使用 Vibe key 可能不被 Mistral 许可。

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

- 多账号故障切换：流式输出前按序尝试，失败账号冷却 300 秒
- 提示词缓存：auto/shared/off 缓存键、压缩感知轮换、真实 cached_tokens 命中率
- 侧边栏 Vibe/API 双额度卡片与统计面板，支持账单 cookie 备用路径
- 原生 node:https 传输，可选 fetch 路径；11 个回归套件与 CI

## 适用场景

- 在 DSH 中用 Mistral Vibe 订阅跑模型路由
- 多个 Mistral 账号间自动故障切换保流式稳定
- 跟踪订阅额度、重置倒计时与当月 API 花费
- 调优提示词前缀以提升缓存命中率

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Mistral subscription (Vibe Pro / Team) provider for DeepSeek Harness (DSH).** Adds the `mistral-pro` model route, 
> L41: - DSH `>= 0.2.1-rc.5` (tested against 0.2.2-rc.5 and 0.2.3-alpha.2)

## 星数曲线

```mermaid
xychart-beta
    title "lordraiden/dsh-mistral-pro 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-11-30 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `38865ad4ae34` · [字段定义](../../DATASET.md)*
