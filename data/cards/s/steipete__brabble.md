# steipete/brabble

⭐ 179 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/steipete/brabble) · [官网](https://brabble.dev) · 个人维护

**macOS/Linux 常驻本地语音守护进程：唤醒词触发并转发指令**

用 Go 编写的常驻语音守护进程，仅本地运行：PortAudio 采集音频，WebRTC VAD 切分片段，whisper.cpp 做转录，识别到唤醒词（默认 "clawd"）后将转录文本通过用户配置的 hook 命令发出（默认转发到 warelay）。提供守护进程生命周期管理、状态 UNIX socket、launchd/systemd 服务安装助手、麦克风与模型管理 CLI，以及 Prometheus 指标端点、PII 掩码开关、队列/冷却/超时防刷机制。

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

- 唤醒词触发 hook：转录文本经可配置命令转发（默认 warelay send）
- 本地 whisper.cpp 转录，支持 5 个 ggml 模型的下载与切换
- launchd/systemd 服务安装与 daemon 生命周期（PID + UNIX socket）
- 队列 + 超时 + 冷却防刷，可选 PII 掩码与 Prometheus 指标

## 适用场景

- 语音唤醒并驱动本地 agent 执行命令
- WAV 文件离线转录并送入自定义 hook
- 以系统服务形式常驻后台监听语音指令

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Always-on, local-only voice daemon for macOS and Linux. Hears your wake word (“clawd” by default), transcribes with 
> L65: - Default hook: `../warelay send "<prefix><text>"`, prefix includes hostname.

## 星数曲线

```mermaid
xychart-beta
    title "steipete/brabble 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-30", "2026-12-07", "2026-12-12", "2026-12-17"]
    y-axis "stars" 173 --> 180
    line [174, 175, 176, 177, 178, 179, 179]
```

2026-11-18 174 → 2026-12-17 179（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ba8d2e608914` · [字段定义](../../DATASET.md)*
