# Wlaeg/antigravity-pet

⭐ 49 · HTML · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Wlaeg/antigravity-pet) · [官网](https://wlaeg.github.io/antigravity-pet/) · 个人维护

**Google Antigravity 的开源像素桌面宠物插件，实时展示 agent 状态**

以 Antigravity 插件形式安装的桌面宠物，通过生命周期钩子（SessionStart/PreToolUse 等）接收 agent 工具调用事件，在悬浮窗口以气泡、徽章与不同姿态展示 agent 正在执行的任务，支持内联批准/拒绝操作。内置 8 个像素角色、社区工坊一键安装自制宠物、单张 PNG 生成程序化动画。原生编译（Windows 用 C#/.NET，macOS 用 Swift），零运行时遥测，本地 IPC 仅绑定回环地址；Node.js 18+ 为 MCP、设置面板与配件生成所必需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Antigravity 生命周期钩子实时映射 agent 工具调用状态
- 内置社区工坊，可在设置内浏览并一键安装自制宠物
- 单张 PNG 经程序化动画引擎生成呼吸、跳跃与挤压拉伸动作
- 支持 11 种语言本地化与应用内自更新

## 适用场景

- 编码时在不切换窗口的情况下查看 agent 当前执行的步骤
- agent 请求工具批准时直接在宠物气泡上批准或拒绝
- 下载或自制像素宠物装扮桌面

## 场景标签

 · 领域:桌面工具/agent 配套工具

## 证据(README 行号)

> L10: An open-source, native pixel-art desktop pet for **Google Antigravity** on **Windows** and **macOS**. It lives quie
> L46: Antigravity agent ──hooks.json──▶ scripts/hook-bridge.mjs ──▶ HTTP 127.0.0.1:47821
> L187: - **What is Antigravity Pet?** A free, open-source pixel desktop pet for Google Antigravity on Windows and macOS. 

## 星数曲线

```mermaid
xychart-beta
    title "Wlaeg/antigravity-pet 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 14 --> 52
    line [17, 21, 22, 23, 27, 28, 29, 31, 33, 34, 37, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49]
```

2026-12-02 17 → 2026-12-31 49（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `92a40a4b3fde` · [字段定义](../../DATASET.md)*
