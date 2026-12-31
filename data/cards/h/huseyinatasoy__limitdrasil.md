# huseyinatasoy/limitdrasil

⭐ 8 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/huseyinatasoy/limitdrasil) · 个人维护

**桌面小部件：显示各 AI 编程工具的用量限额与重置时间**

一个桌面小组件，读取本机已安装的 AI 编程工具（Claude Code、Codex、Copilot CLI、Antigravity、Grok Build 等）的用量查询命令，在其上显示各工具的限额使用进度与重置时间，进度条在 75% 与 90% 处变色。支持 Windows 与 Linux（x86-64, X11/XWayland），提供 14 个主题、多语言右键菜单；程序自身不发起网络请求，仅调用本地官方工具获取数据。实验性标记的工具尚未经真实账号验证。macOS 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过调用本地官方 CLI（如 claude -p /usage、codex app-server）读取用量数据
- 支持 10 种 AI 编程工具，其中多款标记为实验性
- 自身不读取/存储/发送密钥，无自有网络请求与遥测
- 提供 14 个主题与 Windows/Linux 预编译包

## 适用场景

- 在桌面上随时查看 Claude Code 与 Codex 的剩余用量
- 监控多个 AI 编程工具的限额重置时间
- 演示模式（--demo）下无任何 AI 工具时预览界面

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L7: A small desktop widget that shows how much of your AI usage limits you have used, and when they reset.
> L33: |Claude|Your installed Claude Code: `claude -p "/usage"`|

## 星数曲线

```mermaid
xychart-beta
    title "huseyinatasoy/limitdrasil 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 5 --> 9
    line [6, 8, 8]
```

2026-12-25 6 → 2026-12-31 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `76cbb9d5c0c9` · [字段定义](../../DATASET.md)*
