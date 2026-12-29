# iamvicliu/antigravity-suite

⭐ 20 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/iamvicliu/antigravity-suite) · 个人维护 · 中文 README

**为 Google Antigravity 桌面客户端提供汉化、提醒与手机遥控的增强套件**

面向 macOS/Windows 版 Google Antigravity 用户的运行时增强套件，通过调试端口加载插件而不修改官方安装包：提供全中文界面与思考过程自动中译、Dock 未读/待审批角标提醒、扫码手机远程控制（点选问答与权限卡片）、快捷提示词模板、对话压缩防卡顿、多模型额度看板，以及高危命令红框拦停。支持 AI 助手代装或终端脚本安装，提供状态查看、临时关闭与一键卸载命令。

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

- 运行时加载，不改官方安装包与签名，提供一键还原与卸载命令
- 扫码手机远程：同 Wi-Fi 直连、外网加密通道，可远程点选问答与权限卡片
- Dock 角标区分新回复/待审批/高危待批三类状态
- 额度看板按模型池显示剩余额度与恢复倒计时，高危操作强制人工确认

## 适用场景

- 中文环境下使用 Antigravity 时获得全中文界面与思考中译
- 离开电脑时用手机查看 AI 任务进度并远程确认权限卡片
- 长对话变卡前主动压缩上下文、查看剩余额度

## 场景标签

 · 领域:开发工具/AI 客户端增强

## 证据(README 行号)

> L5: > **让 macOS / Windows 版 Google Antigravity 更顺手：全中文界面、切屏不漏提醒、手机极速遥控与点选卡片、长对话防卡死。**
> L6: > **纯运行时加载，绝不修改官方安装包与系统签名，不影响官方升级，随时一键关闭或还原。**
> L90: 适用于 **macOS / Windows + Google Antigravity（兼容 `2.32.x ～ 2.41+`）**（注：macOS Dock 未读角标为 macOS 专属）。

## 星数曲线

```mermaid
xychart-beta
    title "iamvicliu/antigravity-suite 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-29"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-30 17 → 2026-12-29 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a2ceb9d3a08b` · [字段定义](../../DATASET.md)*
