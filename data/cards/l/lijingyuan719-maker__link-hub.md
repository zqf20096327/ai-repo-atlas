# lijingyuan719-maker/link-hub

⭐ 5 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lijingyuan719-maker/link-hub) · 个人维护 · 中文 README

**自部署多设备 AI Agent 中枢与低带宽远程桌面，手机操控多台电脑**

以单个 Go 二进制部署的云端中枢：通过 MCP 将 Mac、Windows、Linux 机器接入同一工作台，支持 24/7 异步多会话 AI 编码任务、会话分叉与跨设备切换；内置 H.264/WebRTC 低带宽远程桌面（Windows DXGI 硬编码、macOS 脏瓦片差分、WebRTC P2P 直连）、多显示器独立窗口、屏幕圈选标注提问，以及经 CDP 直连桌面 Chrome 的悬浮调试窗（共享真实登录态）。需自备 Linux VPS、反向 SSH 隧道与各端节点代理程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 编排 Mac/Windows/Linux 多设备的 AI 编码 agent，支持多会话并发与会话分叉
- 内置低带宽远程桌面：Windows DXGI+硬件 H.264（720p 30–45fps，60–240 KB/s），macOS 脏瓦片 JPEG 静止 0 KB/s
- 屏幕圈选标号直接附加到 prompt 向 AI 提问（Circle & Ask AI）
- 经 CDP 直连桌面 Chrome，无需浏览器扩展即可共享 cookies 与 DevTools 日志

## 适用场景

- 在外用手机操控并引导家中/公司电脑上运行的 AI 编码 agent
- 低带宽 VPS 环境下远程操作多台异构电脑
- 在真实登录会话（SSO/2FA）中查看与操作网页并调试前端
- 跨 Mac 与 Windows 传输文件且不经云盘存储

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Self-Hosted Multi-Device AI Agent Hub & Low-Bandwidth Remote Desktop** — Control your **macOS**, **Windows**, and 
> L21: **Link Hub solves all of these in a single self-hosted Go binary**: let AI run autonomously across your Mac, Window
> L61: - **Multi-Session Concurrency & Steering**: Per-session WebSocket subscriptions allow running parallel AI tasks acr

## 星数曲线

```mermaid
xychart-beta
    title "lijingyuan719-maker/link-hub 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-13 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `993aababb170` · [字段定义](../../DATASET.md)*
