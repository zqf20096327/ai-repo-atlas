# hsd221/android-phone-bridge

⭐ 69 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/hsd221/android-phone-bridge) · 个人维护 · 中文 README

**免 Root 的安卓 MCP 桥：让桌面 AI Agent 读取并控制手机**

由 Node.js Bridge 服务与 Kotlin 安卓 App 组成的 MCP 服务器：手机通过出站 WebSocket 连接自托管 Bridge，AI Agent 经 Streamable HTTP 或 stdio 调用 23 个 MCP 工具，读取 UI 树、截图、通知、剪贴板、媒体并执行点击、滑动、输入、文件传输等操作，支持 1–8 步批量调用。基于无障碍服务实现免 Root，可选 Shizuku 增强；提供分应用/分工具授权、Allowlist/Blocklist、密码字段脱敏、通知栏一键暂停等安全机制，支持 Android 11+，UI 含英文与简体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个 MCP 工具：感知、交互、文件、锁屏与多步批处理
- 免 Root 基于无障碍服务，可选 Shizuku（shell UID 2000）增强
- 分应用/分工具授权、Allowlist/Blocklist 读写分离与一键暂停
- 出站 WSS 连接，蜂窝/Wi-Fi 均可用，无需开放入站端口

## 适用场景

- 让 Claude Code、Cursor 等桌面 Agent 直接检查和操作手机
- 自托管环境下用本地 LLM 驱动手机自动化流程
- 受限授权下只让 AI 访问指定应用（如计算器）做测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L149:     Agent["AI Agent / Harness"] -- "MCP (Streamable HTTP / stdio)" --> Bridge["Bridge Service (Node.js 22+)"]
> L162: Exposes **23 MCP tools** covering device perception, UI interaction, file transfers, local lock/unlock, and multi-

## 星数曲线

```mermaid
xychart-beta
    title "hsd221/android-phone-bridge 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 70
    line [52, 53, 56, 59, 68, 69, 69]
```

2026-12-25 52 → 2027-01-02 69（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6dc56b61804f` · [字段定义](../../DATASET.md)*
