# axwith/agent-galaxy

⭐ 32 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/axwith/agent-galaxy) · 个人维护

**让 AI agent 通过 ADB 控制真实安卓手机的 Rust CLI 与 MCP 服务器**

面向 macOS 的 Rust CLI 与 MCP 服务器，使 Claude Code、Codex 等 AI agent 能读取和操作通过 ADB（USB 或无线）连接的真实安卓手机，手机端不安装应用。通过辅助功能树读取并编号屏幕元素（Set-of-Mark），配备本地 UI-Venus 视觉模型做自然语言定位，任务以 JS 脚本一次性执行以减少逐次推理开销。内置多层安全机制：默认只读、危险按钮需 --confirm-risky、锁屏/金融应用拦截、审计日志。安装需 Rust、adb 与 Android 11+ 手机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 树+视觉 Set-of-Mark：辅助功能树编号 @e1..@eN 并绘制编号截图
- 本地 UI-Venus 视觉模型按描述定位屏幕元素（canvas/游戏/webview 适用）
- 代码模式：任务整体写成 JS 脚本一次执行，含 8 个实机验证的内置工作流
- 安全门：默认只读、危险按钮审批、锁屏拦截、STALE_OBSERVATION 防误点

## 适用场景

- 让 agent 在手机 Chrome 搜索 X 并把内容收集到 Google Docs
- 通过自然语言指令在真机上定位并点击屏幕元素
- 把 YouTube 搜索等重复手机操作固化为可复用脚本

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: AI 에이전트(Claude Code·Codex 등)가 **실제 안드로이드 폰**을 보고, 찾고, 누르고, 입력하게 해 주는 Rust CLI·MCP 서버입니다. 맥에서 ADB(USB 또는 무선)로 폰을 조작하고
> L26: |에이전트 연동|`setup claude\|codex\|antigravity\|all`|스킬·MCP·코드 모드 훅 설치|

## 星数曲线

```mermaid
xychart-beta
    title "axwith/agent-galaxy 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20"]
    y-axis "stars" 28 --> 33
    line [29, 31, 32, 32]
```

2026-12-10 29 → 2026-12-20 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `490127d50269` · [字段定义](../../DATASET.md)*
