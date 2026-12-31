# JMINN0/ai-background-screen

⭐ 5 · JavaScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/JMINN0/ai-background-screen) · 个人维护 · 中文 README

**让 AI agent 在 Android 虚拟屏上后台操作 App 的 MCP 工具**

利用 Android VirtualDisplay 在真机上创建一块用户看不见的虚拟屏，AI agent 在其上运行 App 并执行点击/滑动/中文输入/截图/OCR 等操作，主屏使用不受影响。提供 40 个工具，通过 MCP server 接入 Claude Desktop/Cursor/Cline 等 MCP 客户端，也可经 DSH 插件或独立 Node CLI 使用；浮窗以 MJPEG 实时显示虚拟屏画面，边缘灯效反馈 AI 状态。无 root，需 Android 12+ 且依赖 ADB；银行/支付类 App 因 FLAG_SECURE 无法截图，高风控 App 存在账号风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在真实设备上创建独立虚拟屏，主屏与 AI 操作双向隔离
- MCP server + Node CLI 双形态，40 个操作工具（含 OCR 与模板匹配）
- 浮窗 MJPEG 实时预览与六档边缘灯效状态反馈
- 无需 root，uid 2000(shell) 即可运行

## 适用场景

- 让 AI agent 在后台替我操作手机 App，同时我继续用主屏
- 给 computer-use / GUI agent 接入真实 Android 设备环境
- 个人自动化：比价、内容浏览等自己设备的批量操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: 安卓有一套很少被用到的能力：**创建一块和物理屏幕完全独立的虚拟显示器**
> L145: ### 用 Claude Desktop / Cursor / Cline（不装 DSH）
> L415: │ Node 侧（插件 / CLI / MCP，三种入口共用一套工具）              │

## 星数曲线

```mermaid
xychart-beta
    title "JMINN0/ai-background-screen 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-02 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `e321bbe1b743` · [字段定义](../../DATASET.md)*
