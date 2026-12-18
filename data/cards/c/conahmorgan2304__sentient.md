# conahmorgan2304/sentient

⭐ 48 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/conahmorgan2304/sentient) · 个人维护

**为 Home Assistant 多语音助手提供共享记忆与房间化播报的扩展**

作为 Home Assistant 自定义集成运行，为多个 Assist 代理提供共享的家庭记忆库（可在侧边栏查看、编辑、删除）、按所在房间定向播报（含静音时段、去重、等待他人讲话）、对选定传感器读数的模式观察与建议，以及门窗、摄像头、供暖、能耗等可选功能与时间线。复用 Home Assistant 中已配置的对话代理与 AI Task 实体，无需单独账号或 API key；每个功能有独立开关。需 Home Assistant 2025.10 以上，语音输出需 Assist 卫星或媒体播放器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Assist 代理共享记忆，可在侧边栏审查、编辑、遗忘
- 按房间活动选择播报位置，支持静音时段与去重
- 通过 sentient.say 等动作在自动化中调用播报、提醒、例程
- What leaves the house 页面展示对外 AI 请求的使用元数据

## 适用场景

- 让全屋多个语音助手共享同一份家庭备忘与偏好
- 提醒只在当前使用的房间播报而不是全屋广播
- 外出回家后询问期间发生了什么变化
- 从摄像头画面提问并基于传感器事件设置监视

## 场景标签

`语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Assist agents with Sentient enabled share the same memories and tools, and automations can use the same speech rule
> L64: Enable **Settings → System → This page → Enable Sentient Dashboard** to add a separate dashboard with **Core**, **T
> L77: **Requirements.** Home Assistant **2025.10 or newer**. For voice, configure a compatible Home Assistant conversatio

## 星数曲线

```mermaid
xychart-beta
    title "conahmorgan2304/sentient 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-18"]
    y-axis "stars" 42 --> 49
    line [43, 45, 46, 47, 48, 48]
```

2026-11-19 43 → 2026-12-18 48（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6307402a7a8e` · [字段定义](../../DATASET.md)*
