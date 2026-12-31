# iamaamir/pi-bifrost

⭐ 86 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/iamaamir/pi-bifrost) · [官网](https://iamaamir.github.io/pi-bifrost/) · 个人维护

**为 Pi 编码代理按任务复杂度/价格/速度自动选模型的智能路由扩展**

Pi 的扩展包：在用户已有的 providers 与凭据之上，为每个 prompt 自动选择模型。提供两种路由模式（切换 Pi 当前模型的 Physical、按请求分发的 Auto），由分类器将任务划入 quick/general/frontier 层级，支持自定义层级与模型池、8 种按价格/上下文的选型策略、粘性路由、失败转移、分类缓存与外部分类超时回退；另含订阅额度管理（Dimout）与配置校验/预览命令。安装方式为 pi install npm 包或 GitHub 源。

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

- 按任务复杂度、价格、速度或上下文长度自动路由 Pi 的每个 prompt
- quick/general/frontier 任务层级与自定义模型池（review/docs/longcontext 等）
- 8 种选型策略（cheapest/largest_context/best_value 等）与粘性路由、自动失败转移
- Dimout 订阅额度管理与分类缓存、外部分类超时回退

## 适用场景

- 日常开发中让简单改动走低价模型、复杂任务走高档模型
- 按订阅额度余量自动切换到备选模型以保护 allowance
- 用正则或自定义标准定义自己的路由层级与模型池

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L11: Pi-Bifrost chooses a model for each task in Pi, using your existing providers and credentials.
> L35: - **Auto (recommended):** Select `bifrost/auto` in `/model` dispatches per request with sticky routing and bounded 

## 星数曲线

```mermaid
xychart-beta
    title "iamaamir/pi-bifrost 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-30", "2026-12-31"]
    y-axis "stars" 81 --> 87
    line [83, 84, 83, 84, 82, 83, 84, 85, 86, 86]
```

2026-12-02 83 → 2026-12-31 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `184f86cd2299` · [字段定义](../../DATASET.md)*
