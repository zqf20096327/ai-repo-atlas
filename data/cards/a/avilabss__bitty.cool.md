# avilabss/bitty.cool

⭐ 37 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/avilabss/bitty.cool) · [官网](https://bitty.cool) · 个人维护

**戴在手腕的自托管语音助手，带 LED 表盘与代理审批**

Bitty 是运行在 Wear OS 手表上的自托管助手：按住按键说话，服务端调用所连接的助手生成语音回答；自定义短语（如关灯、唤醒桌面）在一秒内执行且不经过模型。核心机制包括将 Hermes Agent/OpenClaw 及 Claude Code、Codex 等编码代理的权限请求推送到手表上一键批准、全天监听后由 GPU worker 在夜间转录对话，以及通过密封 Web Push 传递消息。自托管要求一台常开机器、Docker 与 https 地址；无 worker 时使用手表自带语音识别。MIT 许可，由个人维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手表端一键批准/拒绝编码代理（Claude Code、Codex、OpenChamber）的权限请求
- 自定义短语本地执行，不经过模型，约一秒完成
- 全天监听并由 GPU worker 夜间转录，可命名声音并过滤电视/噪音
- 自托管：服务器持有全部密钥，消息经密封 Web Push 推送

## 适用场景

- 离家时在手表上批准或拒绝编码代理的执行请求
- 用语音短语控制 Home Assistant 与局域网设备
- 记录一天中谁说了什么供助手记笔记
- 在手表上与自托管语音助手对话

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: Bitty is self-hosted and open source: her server runs on a machine of yours,
> L54:    watch ──HTTPS──▶ Bitty's server ──▶ Hermes or OpenClaw      (the assistant)

## 星数曲线

```mermaid
xychart-beta
    title "avilabss/bitty.cool 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 27 --> 38
    line [28, 29, 34, 37]
```

2026-12-20 28 → 2026-12-23 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `135a6a7dab21` · [字段定义](../../DATASET.md)*
