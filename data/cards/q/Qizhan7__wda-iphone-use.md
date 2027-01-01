# Qizhan7/wda-iphone-use

⭐ 40 · Python · 推送 2026-12-18 · [GitHub](https://github.com/Qizhan7/wda-iphone-use) · 个人维护 · 中文 README

**让 AI 通过 MCP 操控真实 iPhone 的服务器**

在 WebDriverAgent 之上构建的 MCP 服务器，向 AI 客户端暴露 22 个工具：点击、滑动、输入、截屏、读取屏幕文本与 UI 元素树，支持按组选择性加载以节省上下文 token。设备连接走 WiFi 或 Tailscale 远程访问；WDA 部署支持 Mac+Xcode 签名，或仅用 Windows PC 通过预构建包与 Sideloadly 完成。提供 Claude Code/Codex 的 stdio 与 claude.ai/ChatGPT 的 HTTP 两种接入入口，另含微信专用读写工具与 App 布局坐标缓存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个 MCP 工具按 setup/learn/core/wechat/util 分组，可经 WDA_TOOLS 环境变量选择性加载
- 支持 stdio 与 streamable HTTP（含 OAuth/Bearer token）两种连接模式，兼容任意 MCP 客户端
- App 布局学习：扫描一次缓存坐标复用，微信读信约 3 秒、发信约 2-5 秒
- 无需越狱；WDA 部署支持 Mac+Xcode 或仅 Windows PC（Sideloadly 预构建路径）

## 适用场景

- 让 Claude Code / ChatGPT 等客户端远程操作一部真实 iPhone
- 在 Tailscale 网络下从异地控制手机执行点击、输入等任务
- 批量读取与回复微信消息
- 自动化测试或演示 iPhone 上的 App 流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: # wda-iphone-use — Let AI Use a Real iPhone
> L11: - **Let the AI drive it.** Tap, swipe, type, take screenshots and read what is on the screen, through an MCP server

## 星数曲线

```mermaid
xychart-beta
    title "Qizhan7/wda-iphone-use 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-22", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 34 --> 41
    line [35, 36, 38, 39, 40, 40]
```

2026-12-02 35 → 2027-01-01 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4808519c7f62` · [字段定义](../../DATASET.md)*
