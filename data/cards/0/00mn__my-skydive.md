# 00mn/my-skydive

⭐ 6 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/00mn/my-skydive) · 个人维护

**开源 Windows 版 OpenAI Skydive：Gemini 驱动的桌面语音操作代理**

面向 Windows 的开源桌面代理，用户通过语音或文字命令让 AI 模型直接操作鼠标、键盘、应用与 URL。核心机制：Gemini Live 全双工异步引擎接收屏幕帧与指令；Set-of-Marks DPI 网格仅渲染在发给模型的帧上以实现精确指向；Windows UI Automation 点击真实按钮中心；部分操作（launch_app、close_window 等）在声明成功前验证状态变化。限制：需自备 Gemini API key，授予模型无逐步确认的系统控制权，README 提示自担风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Live 全双工异步引擎，支持静默字幕或实时语音两种模式
- DPI 精确 Set-of-Marks 坐标网格（0.1–0.9）仅渲染在发送给模型的帧上
- Windows UI Automation 点击真实控件中心，并对关键操作做状态验证
- remember_lesson 将用户纠错持久化到 lessons.json 并注入后续会话

## 适用场景

- 用语音指挥 AI 打开/排列窗口、拍照、操作浏览器标签
- 让 AI 通过 UI Automation 点击真实按钮完成桌面任务
- 通过口头纠正让代理记住个人操作偏好

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open-source, ultra-clean Windows alternative to OpenAI Skydive.
> L6:  Powered by Gemini Live (`gemini-4-live`) with Set-of-Marks DPI grid pointing, click-through screen overlays, Window
> L21: Most open-source Skydive clones are either **macOS-only**, **too heavy**, or suffer from **inaccurate clicking**, *

## 星数曲线

```mermaid
xychart-beta
    title "00mn/my-skydive 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-25 6 → 2026-12-26 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `60fd999184a5` · [字段定义](../../DATASET.md)*
