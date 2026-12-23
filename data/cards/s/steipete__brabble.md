# steipete/brabble

⭐ 179 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/steipete/brabble) · [官网](https://brabble.dev) · 个人维护

**本地唤醒词语音输入工具：转写语音并触发命令**

面向 macOS 与 Linux 的语音输入工具：监听唤醒词后用 whisper.cpp 在本机转写语音，将转写文本作为参数传给用户配置的 hook 命令（如 agent CLI），音频不出本机。以 Go 编写，需先安装并编译 whisper.cpp 库（macOS 需 Metal，Linux 关闭 Metal），依赖 PortAudio 采集、WebRTC VAD 分段。提供 daemon 生命周期管理、麦克风/模型管理、launchd/systemd 服务安装、Prometheus 指标端点，以及针对 WAV 文件的离线转写测试路径。无默认 hook 命令，需在 config.toml 中自行配置。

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

- 唤醒词监听 + whisper.cpp 本地转写，音频不出本机
- 转写文本经 hook 命令下发，支持多条 hook 规则与 PII 掩码开关
- launchd/systemd 用户服务安装与 Prometheus 指标端点
- WAV 文件离线转写路径便于测试（8/16/24/32-bit PCM）

## 适用场景

- 语音说出唤醒词后口述任务给本地 agent 命令
- 对 WAV 录音文件离线跑转写并送入自定义处理命令
- 在本地以服务方式常驻麦克风监听，不出云端

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Brabble listens for a wake word on macOS and Linux, transcribes speech locally with whisper.cpp, and runs a command 
> L64: - Wake word (case-insensitive) is stripped before dispatch; disable with `--no-wake` or `BRABBLE_WAKE_ENABLED=0`. I
> L68: - Set `hook.command` to an executable and `hook.args` to its argument list. Brabble appends the prefixed text as a 

## 星数曲线

```mermaid
xychart-beta
    title "steipete/brabble 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-07", "2026-12-12", "2026-12-23"]
    y-axis "stars" 175 --> 180
    line [176, 177, 178, 179, 179]
```

2026-11-24 176 → 2026-12-23 179（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c8ddfa7f95dc` · [字段定义](../../DATASET.md)*
