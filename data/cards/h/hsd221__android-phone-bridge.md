# hsd221/android-phone-bridge

⭐ 69 · Kotlin · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/hsd221/android-phone-bridge) · 个人维护

**让 AI agent 通过 MCP 免 Root 控制安卓手机的自托管桥**

由 Node.js Bridge 服务与 Kotlin 安卓 App 组成：手机以出站 WebSocket 连接自托管 Bridge，通过 23 个 MCP 工具暴露设备感知（UI 树、截图、通知、剪贴板、定位）、输入操作、文件传输与多步批处理。面向使用 Claude Code、Cursor 等 MCP 客户端并希望其访问安卓 11+ 设备的开发者。支持分应用/分工具授权、密码字段脱敏与一键暂停；规划推理留在宿主 agent，本产品不做 AI 推理本身。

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

- 23 个 MCP 工具覆盖感知、操作、文件与 1–8 步 phone_batch 批处理
- 免 Root，基于无障碍服务，可选 Shizuku 增强非 root 能力
- 分应用/分工具授权与 Allowlist/Blocklist 读写分离
- 出站 WSS 连接，流量网络（4G/5G）与 Wi-Fi 均可用

## 适用场景

- 让桌面 MCP 客户端读取和操作自己的安卓手机
- 在无局域网环境下通过流量远程桥接手机
- 以自托管方式控制手机并保持数据不经云端中继

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Let Claude Code, Cursor, or your own LLM see and control Android 11+ over Wi-Fi or 4G/5G — no root, no cloud relay
> L149:     Agent["AI Agent / Harness"] -- "MCP (Streamable HTTP / stdio)" --> Bridge["Bridge Service (Node.js 22+)"]
> L162: Exposes **23 MCP tools** covering device perception, UI interaction, file transfers, local lock/unlock, and multi-

## 星数曲线

```mermaid
xychart-beta
    title "hsd221/android-phone-bridge 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 51 --> 70
    line [52, 53, 56, 59, 68, 69]
```

2026-12-25 52 → 2027-01-01 69（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `20a12753c48a` · [字段定义](../../DATASET.md)*
