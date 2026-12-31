# MFaiqKhan/OpenView

⭐ 4 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MFaiqKhan/OpenView) · 个人维护

**开源语音桌面操作 agent，Linux/Windows 可用本地模型**

语音驱动的计算机使用 agent：用户口述任务，agent 通过无障碍树读取屏幕、调用本地或云端模型执行点击、输入等桌面操作，覆盖邮件、购物、网页研究、文件操作等任务。安全机制包括危险操作（付款/发送/删除）前语音确认、密码字段与应用黑名单遮挡、任务级撤销快照。主平台为 KDE Plasma 6（Wayland/X11），Windows 处于早期阶段，需 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无障碍树读取屏幕，小本地模型即可操作
- 支持 Ollama/LM Studio 本地模型及多家云模型
- 危险操作前置确认、窗口遮挡与任务级快照撤销
- Gemini Live 实时视频模式与手机 Wi-Fi 远程控制

## 适用场景

- 口述让电脑完成网页搜索比价、填表发邮件等任务
- 用本地模型在离线环境下操作桌面
- 手机远程给家中电脑下达任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **You talk. Your computer does the work.**
> L73: |Your choice of model|✅ local (Ollama, LM Studio) or Claude, Gemini, OpenAI, DeepSeek, OpenRouter, Groq and more|❌ 
> L95: - **It reads the screen like a screen reader.** Buttons, fields and lists come from the accessibility tree, so a sm

## 星数曲线

```mermaid
xychart-beta
    title "MFaiqKhan/OpenView 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 4, 4]
```

2026-12-21 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `096198adc66e` · [字段定义](../../DATASET.md)*
