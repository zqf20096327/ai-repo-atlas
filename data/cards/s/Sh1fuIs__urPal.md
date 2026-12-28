# Sh1fuIs/urPal

⭐ 23 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Sh1fuIs/urPal) · [官网](https://github.com/Sh1fuIs/urPal/releases/latest) · 个人维护

**Windows 桌面 AI 代理：双代理并排比较网站、语音改道**

开源（GPL-3.0）的 Windows 桌面自动化代理应用，定位为 OpenAI Skydive 的开源替代。用户用语音或文字下达任务，代理在真实 Windows 应用与浏览器中代为操作；支持两个代理各占一个浏览器窗口并排比较同一商品，语音中改指令时一个继续、另一个切换目标。机制上通过 Windows 无障碍接口按名称定位按钮而非截图猜测，只共享工作窗口，发送/购买/删除前弹出卡片等待用户确认。使用用户自备的 Gemini Live API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双代理并排工作，语音中途改道时互不中断
- 通过 Windows 无障碍信息按名称定位控件，多数点击不动用鼠标
- 发送、发布、购买、删除等操作前弹卡确认
- 任务后自查：第二个 Gemini 会话核对每项要求

## 适用场景

- 在两个电商站点间并排比较同一商品价格
- 语音口述任务让代理在 Windows 应用中代为完成
- 无需管理员权限的桌面自动化（安装器免 admin）

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Best alternative to OpenAI Skydive
> L5:  Tell Fast urPal what you need. Watch it work across your Windows apps.
> L101: You talk, and one model does everything: **Gemini 3.8 Live** hears you, sees the window and decides what to press.

## 星数曲线

```mermaid
xychart-beta
    title "Sh1fuIs/urPal 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 5 --> 24
    line [6, 8, 12, 13, 15, 18, 19, 20, 23, 23]
```

2026-12-14 6 → 2026-12-28 23（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bcc7024763ad` · [字段定义](../../DATASET.md)*
