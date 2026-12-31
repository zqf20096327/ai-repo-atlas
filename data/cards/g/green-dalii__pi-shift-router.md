# green-dalii/pi-shift-router

⭐ 17 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/green-dalii/pi-shift-router) · [官网](https://shiftrouter.greenerai.top) · 个人维护 · 中文 README

**为 Pi 编码 Agent 逐轮选模型的成本优化路由扩展**

pi-coding-agent 的扩展：每条消息由一个小型判别器决定走便宜 Fast 链还是强 Smart 链，判别输出置信度并与成本平衡阈值 θ（默认 0.33）比较；升级即时生效、降级需两次连续 fast 判定，同供应商时启用缓存感知路由避免重复计费。支持三种判别模式（Fast 链、专用 LLM 链、Beta 决策模型）与任务级编排（需 pi-subagents）。单配置文件、无代理无服务器，MIT 许可。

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

- 逐轮判别路由：置信度阈值 θ 决定升/降档，θ 可通过 sport/eco 档位调整
- 多模型回退链与缓存感知降级抑制
- 支持输出校准概率的决策模型判别（Jev、OpenAI Decisions 等，Beta）
- 任务级编排：Smart 规划并委派 Fast 子代理实现

## 适用场景

- 为编码 Agent 会话自动在便宜与旗舰模型间切换以控制成本
- 为不同难度任务配置多供应商回退链
- 使用决策模型做低延迟任务分级的实验

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: **At a glance.** pi-shift-router is a pi-coding-agent extension that picks a model for each message. Routine turns 
> L29: |Judge modes|Fast chain (default) · dedicated LLM chain · decision model (Beta)|
> L115: **Judging became its own model class.** In September 2026 TypeSafe shipped **Jev**, a System One model: give it a 

## 星数曲线

```mermaid
xychart-beta
    title "green-dalii/pi-shift-router 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `73abede37670` · [字段定义](../../DATASET.md)*
