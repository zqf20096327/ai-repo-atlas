# hsd221/android-phone-bridge

⭐ 59 · Kotlin · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/hsd221/android-phone-bridge) · 个人维护 · 中文 README

**给 AI Agent 提供低 Token、免 Root 的安卓手机 MCP 控制桥**

自托管的 Node.js Bridge 与安卓 APK 组成 MCP 服务：手机端通过 Accessibility Service 读取 UI 树、执行点击/滑动/输入等操作，经出站 WebSocket 连接到 Bridge，向 MCP 客户端（Streamable HTTP 或 stdio）暴露 23 个工具，覆盖设备感知、UI 交互、文件传输、锁屏与多步批量调用。免 Root，可选用 Shizuku 增强能力；支持分应用/分工具授权、允许与阻止清单、密码字段遮蔽与一键暂停。README 自述基准对比显示其 Token 与耗时指标较低。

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

- 暴露 23 个 MCP 工具：感知、控制、文件、锁屏与 phone_batch 批量调用
- 免 Root，基于 Accessibility Service，可选用 Shizuku 增强
- 分应用/分工具授权、Allowlist/Blocklist、密码字段保护与一键暂停
- 手机出站 WSS 连接，无需开放入站端口，自托管且兼容本地 LLM

## 适用场景

- 让 Claude Code/Cursor 等桌面 Agent 读取和操作安卓手机
- 通过蜂窝或 Wi-Fi 远程控制手机上的应用完成任务
- 在隐私要求下用本地 LLM 做推理并保持数据不落盘

## 场景标签

`GUI 自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Let Claude Code, Cursor, or your own LLM see and control Android 11+ over Wi-Fi or 4G/5G — no root, no cloud relay
> L109: > Streamable HTTP works directly in clients such as Cursor, Claude Code, and VS Code; replace the URL with `http:/
> L143:     Agent["AI Agent / Harness"] -- "MCP (Streamable HTTP / stdio)" --> Bridge["Bridge Service (Node.js 22+)"]

## 星数曲线

```mermaid
xychart-beta
    title "hsd221/android-phone-bridge 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 51 --> 60
    line [52, 53, 56, 59]
```

2026-12-25 52 → 2026-12-28 59（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a5371e44e52c` · [字段定义](../../DATASET.md)*
