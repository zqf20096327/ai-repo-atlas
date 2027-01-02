# DanMo661/dsh-visor

⭐ 12 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/DanMo661/dsh-visor) · [官网](https://danmo661.github.io/dsh-visor/) · 个人维护 · 中文 README

**给 DeepSeek Harness 加实时 TPS/花费 HUD 与可复用多智能体工作流的插件**

一个运行在 DeepSeek Harness 宿主上的插件：替换输入框底部统计条，实时展示解码速率（六档色阶与 300 tok/s 极光动效）、按 tokenUsage 增量记账的分段花费账本、缓存命中率与上下文占用告警；提供 ZCode 风格工作流系统，将多智能体编排存为 .dwf.js 文件带参复用，附 /workflow 命令、三套内置模板、运行 Diff 对比与 SSE 时间线抽屉。另含模型面板、GLM Coding Plan 额度双环、子智能体状态卡片与权限模式着色。零第三方运行时依赖，纯本地运行、无遥测，实测平台为 Windows Desktop。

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

- 实时 TPS/花费/缓存/上下文 HUD，内置 DeepSeek 官方与多家厂商公开价目表
- ZCode 风格 /workflow 多智能体工作流：保存、带参运行、Diff 对比、报告导出
- GLM Coding Plan 5 小时与每周额度双环显示，API Key 仅在 Host 侧使用
- 零第三方依赖，纯本地运行、无遥测，支持明暗双主题与多窗口设置同步

## 适用场景

- 写代码时实时盯住吐字速度、花费和上下文余量
- 把跑顺手的多智能体编排存成模板下次一键复用
- 使用 GLM Coding Plan 时监控额度消耗与重置倒计时
- 跟踪后台子智能体的运行进度并随时停止

## 场景标签

`多智能体` `编码 Agent` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: **DeepSeek Harness 的极光驾驶舱 & ZCode 风格工作流工作台**
> L7: 给 DeepSeek Harness 装上一块趁手的实时仪表盘，并把 ZCode 那套可复用多智能体工作流完整搬进来——零第三方依赖、明暗主题原生跟随、装完即用。
> L159: - 在 DeepSeek Harness `0.2.2-rc.5 ~ 0.3.0-rc.2`（Windows Desktop）上实测通过，零第三方运行时依赖，纯本地运行、无遥测。

## 星数曲线

```mermaid
xychart-beta
    title "DanMo661/dsh-visor 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-30 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `f41e0d712e98` · [字段定义](../../DATASET.md)*
