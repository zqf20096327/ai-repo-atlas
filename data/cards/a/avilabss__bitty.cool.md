# avilabss/bitty.cool

⭐ 45 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/avilabss/bitty.cool) · [官网](https://bitty.cool) · 个人维护

**戴在手腕上的自托管语音助手：LED 表盘 + 代理审批**

自托管的开源腕上助手：服务器运行在用户自己的机器上，手表端为 Wear OS/独立 Android 手表/Apple Watch 应用，按住按键说话即可获得语音回答。内置秒级自定义短语命令（无需模型）、AI 代理与编码代理的权限审批推送、全天监听与夜间转写（区分说话人）。组件包括 Python 服务器、Kotlin/Swift 手表端、SvelteKit 控制台、GPU worker（ hearing/speaking/转写）、Hermes/OpenClaw 插件及 Claude Code/Codex 钩子；通过 clone + install.sh 部署，服务器依赖 PostgreSQL、Docker 与 HTTPS 地址。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住说话即语音回答，支持第二语言与仅响应主人声音
- AI 代理权限审批推送到手腕，手表端不提供 Always 选项
- 全天监听 + 夜间批量转写，可区分说话人并过滤电视/噪音
- 无模型短语命令秒级执行，运行前需用户批准

## 适用场景

- 不在电脑前时在手表上批准 Claude Code/Codex 的执行请求
- 通过语音短语控制 Home Assistant、电脑唤醒等家庭设备
- 自托管环境下面向家庭全天的语音记录与转写

## 场景标签

`语音 Agent` `AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L5: Bitty is an assistant on your wrist, with a face made of LEDs. Hold the
> L11: Bitty is self-hosted and open source: her server runs on a machine of yours,
> L54:    watch ──HTTPS──▶ Bitty's server ──▶ Hermes or OpenClaw      (the assistant)

## 星数曲线

```mermaid
xychart-beta
    title "avilabss/bitty.cool 星数(近 10 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 46
    line [28, 29, 34, 37, 40, 42, 43, 44, 45, 45]
```

2026-12-20 28 → 2027-01-02 45（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e5956e8a97bc` · [字段定义](../../DATASET.md)*
