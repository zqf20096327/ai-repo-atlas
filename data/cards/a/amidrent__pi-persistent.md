# amidrent/pi-persistent

⭐ 4 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/amidrent/pi-persistent) · 个人维护

**Pi 编码代理扩展：跨回合持续推理与会话级目标循环**

面向 Pi 编码代理的零依赖扩展包，提供两部分机制：一是在 Astra 兼容模型上启用可续期的持久推理模式（虚拟模型别名、/persist 开关、可配置 reasoning deadline 与 wire 编码方式）；二是会话内 /goal 目标循环，支持任意模型，通过 --verify 命令与 --deliverable 产物校验目标完成，支持暂停/恢复/wave 换上下文与 token/时长预算。安装依赖 Pi 1.10+ 与 Node.js 22.19+，校验器需 POSIX shell。附 Terminal-Bench 基准数据与 pi-goal 0.1.7 迁移路径。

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

- /goal 循环：--verify 命令校验、--deliverable 产物校验、token/时长/wave 预算控制
- /persist 持久推理：虚拟模型别名、可续期 deadline（默认 24h）、多种 wire 编码路由
- TUI footer 显示用量、缓存命中、成本与上下文压缩指标，可配置退出
- 1.0 版本报告 97.0%–99.5% 连续回合 prompt 缓存命中率

## 适用场景

- 给 Pi 设定跨多回合的长目标，用测试命令自动验证完成
- 在 Astra 模型上保持推理连续性并追踪缓存与成本
- 从 pi-goal 0.1.7 迁移到统一的目标管理包

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Give Pi a goal, a way to check it, and room to keep working across turns. The extension combines renewable persisten
> L19: Use Pi 1.10.0 or later on Node.js 22.19.0 or later. The verifier uses a POSIX shell and process groups. The package
> L123: ```text

## 星数曲线

```mermaid
xychart-beta
    title "amidrent/pi-persistent 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a7e263ac9e88` · [字段定义](../../DATASET.md)*
