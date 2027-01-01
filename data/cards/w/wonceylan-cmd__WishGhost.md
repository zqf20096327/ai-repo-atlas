# wonceylan-cmd/WishGhost

⭐ 5 · Kotlin · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/wonceylan-cmd/WishGhost) · 个人维护

**让 AI Agent 在 Android 虚拟第二屏后台操控手机的执行器**

运行在 Android 手机上的 Agent 执行器：为任意 MCP 兼容 Agent 提供 32 个工具，通过虚拟第二显示器在后台操作应用（主屏与熄屏不受干扰），经 WSS 出站连接自建 VPS 上的盲中继，端到端加密且无 ADB 依赖。本地执行四档安全策略（放行/弹窗确认/人工接管/硬拒绝），内置无障碍树+ML Kit OCR 元素定位、技能录制回放与 AppOps 隐私审计。安装需自备 VPS 部署中继并从源码构建 APK，授予无障碍/Shizuku/通知权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 虚拟第二屏后台操作，支持熄屏定向唤醒（0.58%/天耗电实测值）
- 盲中继 + 端到端加密，无需 PC 常驻或 ADB 线缆
- 本地四档安全策略：支付/银行/钱包类硬拒绝，OTP/密码字段人工接管
- MCP server 提供 32 个工具，支持元素引用定位与陈旧屏幕拒点

## 适用场景

- 让 Claude Code/Codex 等桌面 Agent 远程代办手机上的重复操作
- 通过 Agent 批量执行安装、整理、发送等日常手机任务
- 用 AppOps 审计哪些应用在后台读取位置/通讯录/剪贴板

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: WishGhost lets any AI agent operate an Android phone in the background:
> L53: - **MCP server**: 32 tools for Claude Code / Codex / any MCP agent.
> L93:     A[Brain: any AI agent<br/>MCP / brain-client] -->|encrypted tasks| B[Blind relay<br/>your VPS, ciphertext only]

## 星数曲线

```mermaid
xychart-beta
    title "wonceylan-cmd/WishGhost 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-21 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `517d2138fab1` · [字段定义](../../DATASET.md)*
