# waifuai/waifu-sprites

⭐ 24 · JavaScript · MIT-0 · 推送 2026-12-16 · [GitHub](https://github.com/waifuai/waifu-sprites) · [官网](https://hermes-agent.nousresearch.com/marketplace/waifu-sprites) · 个人维护

**hermes-agent 的桌面看板伴侣插件，实时可视化 agent 状态与情绪**

为 hermes-agent 仪表盘提供的伴侣插件：通过 agent hooks 更新 state.json，前端轮询 /status 并播放对应视频片段，呈现 idle、typing、thinking、speaking 等 12 种状态与 12 种情绪；情绪由回复文本关键词表检测，RANSOC 选择器避免连续重复片段。默认渲染器为视频 sprites，可选 Live2D 渲染器（56 个固定 CDN 模型）驱动同一状态流。零依赖，后端为宿主已有的 FastAPI，前端单文件无构建步骤；代理 0.13+，片段可切换本地以完全离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 种状态与 12 种情绪的实时映射，前端轮询 /status 播放对应片段
- 回复文本关键词表驱动的情绪检测与 RANSOC 防重复选择器
- 双渲染器：视频 sprites 与可选 Live2D（沙箱 iframe + SRI + 固定版本钉）
- 零依赖、无构建步骤，声明无遥测、无回传

## 适用场景

- 给 hermes-agent 仪表盘加一个可视化状态伴侣
- 离线环境下用本地 mp4 片段运行伴侣动画
- 在 Live2D 模型库中切换不同角色形象响应 agent 状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Video-based AI companion for hermes-agent.**
> L26: Agent hooks update `state.json`, the backend exposes it under
> L104: plugin if prompted. Requires hermes-agent 0.13 or newer (`requires_hermes:

## 星数曲线

```mermaid
xychart-beta
    title "waifuai/waifu-sprites 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-10", "2026-12-16", "2026-12-21"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-22 21 → 2026-12-21 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `36bfa2ef27ed` · [字段定义](../../DATASET.md)*
