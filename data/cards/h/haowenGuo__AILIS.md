# haowenGuo/AILIS

⭐ 15 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/haowenGuo/AILIS) · [官网](https://150.109.13.189/Test/) · 个人维护

**带 VRM/Live2D 形象与长期记忆的开源桌面 AI 伴侣**

跨平台桌面应用（Windows/macOS/Linux 安装包），安装后无需单独的 Node.js 或 Python 环境。用户可与 AI 对话，它读取本地文件并检索过往会话；语音识别在本地运行，开启语音合成后形象会对口型说话；长期记忆机制会总结长对话并检索早期消息；工具调用由本地运行时执行权限控制，可在 Agent Lab 中查看每次调用。可通过 AILIS Cloud 或自行配置模型接入，在线模型与托管语音可能产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音识别与 Live2D 形象口型同步
- 长期记忆：总结长对话并可检索早期消息原文
- 本地运行时强制工具权限，Agent Lab 逐条检查工具调用
- 提供 GAIA/LoCoMo/Terminal-Bench 等 Agent 评测结果与复现说明

## 适用场景

- 在桌面端与 AI 对话处理日程、文档比对等日常任务
- 需要能记住此前对话内容的桌面助手
- 本地语音输入驱动的虚拟形象交互
- 测试和复现通用 Agent 在 GAIA 等基准上的表现

## 场景标签

`AI 助手` `Agent 记忆` `语音 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Open-source AI assistant for your desktop
> L7:  Talk to AILIS, work with local files and pick up past conversations using the model of your choice.
> L60: ## How does the agent perform?

## 星数曲线

```mermaid
xychart-beta
    title "haowenGuo/AILIS 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 16
    line [12, 13, 14, 15, 15]
```

2026-12-02 12 → 2027-01-01 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `963540a32704` · [字段定义](../../DATASET.md)*
