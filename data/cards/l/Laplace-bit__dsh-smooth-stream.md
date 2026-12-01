# Laplace-bit/dsh-smooth-stream

⭐ 104 · JavaScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/Laplace-bit/dsh-smooth-stream) · [官网](https://laplace-bit.github.io/dsh-smooth-stream/) · 个人维护 · 中文 README

**为 DeepSeek Harness Web UI 提供流式渲染与平滑滚动插件**

面向 DeepSeek Harness（dsh）的 Web UI 插件，将模型 SSE 分块流的内容呈现与视口滚动拆为两个独立物理状态机，在 rAF 帧内连续积分，缓解分块到达导致的视觉跳跃与滚动抖动。包含自适应字符揭示引擎、二阶阻尼弹簧跟随引擎、合成层 transform 位移补偿、闭环背压控制、按阶段思考块折叠策略与对数淡入效果。通过 dsh 插件命令安装，支持 0.1.x 至 0.2.x 多个内核版本的运行时适配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内容呈现与视口运动分离的 rAF 连续积分架构
- 基于积压队列深度的自适应字符揭示与闭环背压控制
- 二阶阻尼弹簧跟随引擎配合 transform: translate3d 位移补偿
- 三种手感预设（realtime/balanced/silky）与 Web 界面内配置面板

## 适用场景

- DeepSeek Harness 用户希望长篇流式生成有更平滑的阅读体验
- 高速代码生成场景下减少滚动跳动与换行突移
- 开发者需要验证流式渲染的平滑度基准

## 场景标签

 · 领域:LLM 基础设施/前端 UI 插件

## 证据(README 行号)

> L4: > 为 DeepSeek Harness（`dsh`）打造的物理流式渲染与合成层补偿跟随引擎。
> L24: `dsh-smooth-stream` 将**内容呈现**与**视口运动**拆分为两个独立的物理状态机，在每一帧动画回调（rAF）中连续积分，彻底消除跳跃感。

## 星数曲线

```mermaid
xychart-beta
    title "Laplace-bit/dsh-smooth-stream 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-01"]
    y-axis "stars" 87 --> 105
    line [88, 90, 91, 92, 90, 95, 98, 99, 100, 101, 102, 103, 104, 104]
```

2026-10-29 88 → 2026-12-01 104（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5bd8f5b6585b` · [字段定义](../../DATASET.md)*
