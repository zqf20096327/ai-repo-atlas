# steipete/brabble

⭐ 179 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/steipete/brabble) · [官网](https://brabble.dev) · 个人维护

**本机唤醒词语音转写工具，触发自定义命令**

面向 macOS 与 Linux 的语音触发工具：监听唤醒词，用 whisper.cpp 在本地转写语音，音频不出机器；转写文本作为参数交给用户配置的 hook 命令执行。提供 CLI 管理 daemon 生命周期、麦克风选择、whisper.cpp 模型下载与切换、launchd/systemd 服务安装；支持 WebRTC VAD 分段、多条 hook 规则按唤醒词匹配、Prometheus 指标端点与 PII 遮蔽开关。需自行编译 Go 源码并准备 whisper.cpp 库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- whisper.cpp 本地转写，音频不出机器
- 唤醒词剥离后把文本作为参数传给可配置 hook 命令
- launchd/systemd 用户服务安装与 PID+UNIX socket daemon 管理
- 内置模型注册表：下载/切换 5 个量化 whisper 模型

## 适用场景

- 本机语音唤醒后触发自定义 agent 命令
- 离线场景下对 WAV 文件做本地转写
- 以自托管服务常驻监听麦克风并记录转写日志

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Brabble listens for a wake word on macOS and Linux, transcribes speech locally with whisper.cpp, and runs a command 
> L66: - Set `hook.command` to an executable and `hook.args` to its argument list. Brabble appends the prefixed text as a 

## 星数曲线

```mermaid
xychart-beta
    title "steipete/brabble 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-07", "2026-12-12", "2026-12-22"]
    y-axis "stars" 175 --> 180
    line [176, 177, 178, 179, 179]
```

2026-11-23 176 → 2026-12-22 179（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `4ae5ad96011b` · [字段定义](../../DATASET.md)*
