# ZYXenon/Gemini-desktop-pet

⭐ 3 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ZYXenon/Gemini-desktop-pet) · 个人维护 · 中文 README

**桌面宠物：联动 Antigravity/Gemini CLI 会话状态显示动画**

基于 Python + PySide6 的透明置顶桌面宠物，内置 7 套逐帧无缝循环动画及物理过渡、点击互动片段。通过 hooks 与 Antigravity/Gemini CLI 联动，将 SessionStart、PreToolUse、Stop 等生命周期事件映射为动画状态；提供命令审批弹窗（60 秒倒计时）、多会话优先级调度、额度监控与双账号重置提醒、本地 HTTP API 与文件监听、Running/Todo 与日历插件及自定义角色转换脚本。主要在 Windows 10/11 测试，美术素材为非官方同人作品，禁止商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Antigravity 与 Gemini CLI hooks，动画实时同步工具调用生命周期
- 命令审批卡片（60 秒倒计时）与额度监控、双账号重置倒计时
- 本地 HTTP API 与 data/status.json 文件监听，任意脚本可更新状态
- 绿幕视频转透明 WebP 动画脚本，支持自制角色

## 适用场景

- 写代码时让宠物实时反映 AI 编码助手的会话状态
- 监控 Gemini 额度并在重置窗口到达时收到提醒
- 用日历与 Todo 插件管理工作日程

## 场景标签

 · 领域:桌面工具/AI 编码助手可视化

## 证据(README 行号)

> L7: A lightweight, Codex-Pets-style **transparent desktop companion** built with **Python + PySide6**, featuring **7 cus
> L18: - **Native Antigravity Hooks + auto-launch**: Opening Antigravity automatically wakes Gemi up (detached, single-ins

## 星数曲线

```mermaid
xychart-beta
    title "ZYXenon/Gemini-desktop-pet 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `775fbd3a0ced` · [字段定义](../../DATASET.md)*
