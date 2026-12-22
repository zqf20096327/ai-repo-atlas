# eriktaveras/modelnap

⭐ 26 · Swift · MIT · 推送 2026-12-05 · [GitHub](https://github.com/eriktaveras/modelnap) · [官网](https://modelnap.com) · 个人维护

**macOS 菜单栏应用：控制 Ollama 开关并释放闲置模型内存**

一个原生 Swift 编写的 macOS 菜单栏应用，用于在本地管理 Ollama：一键或快捷键 ⌥⌘O 开关 Ollama，按安装方式（Ollama.app、brew services、LaunchAgent、手动 ollama serve）识别并采用对应的启停机制；每 2.5 秒通过统计 runner 进程 CPU 时间检测闲置模型，可配置在闲置 5–60 分钟后卸载模型释放 RAM。还支持管理 Splash (Inco AI) 的启停与内存显示、查看已装模型列表与系统内存状态。分发签名的 .dmg 安装包，MIT 许可，不收集遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测 Ollama 的安装机制并以对应方式启停（launchctl/SIGTERM 等）
- 基于 runner 进程 CPU 时间的闲置检测与自动卸载模型释放内存
- 支持 Splash (Inco AI) 的启停、真实内存读取与闲置停止
- 提供 modelnap:// URL scheme，可由 Raycast/Alfred/Shortcuts 控制

## 适用场景

- Mac 上跑 20–30GB 本地模型后想拿回闲置占用的内存
- 不想用 Terminal 就能开关 Ollama
- 让 Ollama 闲时卸载模型、来消息时自动重载

## 场景标签

 · 领域:本地 LLM 运行管理工具

## 证据(README 行号)

> L34: **ModelNap** lets the model sleep when you don't need it and gives you one-click control over Ollama, no Terminal r
> L41: |🔍|**Detects your install**|Ollama.app, `brew services`, your own LaunchAgent or a manual `ollama serve`. It stops 
> L117: Every 2.5 s the app adds up the runners' CPU time (`proc_pid_rusage`). If it grows by more than **0.08 s**, or the

## 星数曲线

```mermaid
xychart-beta
    title "eriktaveras/modelnap 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-14", "2026-12-22"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-23 24 → 2026-12-22 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8d667737e0e0` · [字段定义](../../DATASET.md)*
