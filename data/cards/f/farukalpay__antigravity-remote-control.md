# farukalpay/antigravity-remote-control

⭐ 4 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/farukalpay/antigravity-remote-control) · 个人维护

**手机远程控制 macOS 上 Antigravity 编码代理会话的工具**

运行在 macOS 菜单栏的 Swift HTTP 伴侣程序，配合手机浏览器使用的 Web 客户端：通过只读读取 Antigravity 的 SQLite 会话索引与 JSONL 转录文件展示对话、diff 与命令输出，通过 macOS Accessibility 树定位控件并执行点击，实现切换模型、调整 thinking effort、发送消息与自动批准一次性授权请求。要求 macOS 13+ 与 Swift 6 工具链，仅支持独立版 Antigravity.app（排除 IDE 版），本地模式为 HTTP，可自建 VPS + Caddy + SSH 隧道实现外网访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地 SQLite/JSONL 转录，实时展示对话、diff、子代理报告
- 经 macOS Accessibility 树定位控件，代替人点击一次性授权按钮
- 即使 Request Review 菜单锁定也可自动接受符合条件的审批（永久授权仍需人工）
- SSE 流式推送更新；扫码 + 六位 PIN 配对；提供演示模式 make run-demo

## 适用场景

- 离开电脑时在手机上跟进编码代理的执行进度并批准命令
- 在锁定 Request Review 的账号上自动接受一次性授权请求
- 在手机上为会话切换模型与调整 thinking effort
- 通过自建 VPS + HTTPS 从外部网络访问家中的 Antigravity 会话

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Control a running **Antigravity** session from your phone. Read the latest diff, send a follow-up with a specific mo
> L51: TranscriptStore opens Antigravity’s SQLite conversation index read-only. For each known conversation it prefers the

## 星数曲线

```mermaid
xychart-beta
    title "farukalpay/antigravity-remote-control 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `30412a3464f4` · [字段定义](../../DATASET.md)*
