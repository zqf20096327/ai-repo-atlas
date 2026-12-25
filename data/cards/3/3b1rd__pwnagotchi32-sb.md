# 3b1rd/pwnagotchi32-sb

⭐ 27 · JavaScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/3b1rd/pwnagotchi32-sb) · 个人维护

**32 位树莓派上的 pwnagotchi 分支：强化学习 WiFi 握手采集**

pwnagotchi（@evilsocket 创建）的分支，运行于 32 位 Raspberry Pi，基于 A2C 强化学习从周围 WiFi 环境学习以最大化可破解的 WPA 密钥材料采集，输出 hashcat 支持的 PCAP 握手文件（PMKID、完整/半 WPA 握手）。本分支将系统切换到 PyTorch 与 Stable Baselines3，支持不重启服务即停止训练循环、在线切换 LEARN/EVAL 至 AUTO 模式，AI 在 bored 状态即暂停，并改为安全处理 SIGTERM 备份 brain 文件。基础系统为 Raspberry Pi OS 11 (Bullseye)，GPL3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 A2C 的强化学习 agent，从 WiFi 环境中学习采集 WPA 握手材料
- 训练后端切换至 PyTorch/Stable Baselines3，支持不重启切换 LEARN/EVAL/AUTO 模式
- 多设备可在近距离广播彼此存在并分工信道协作
- SIGTERM 安全关停并备份 brain 文件

## 适用场景

- 在 Raspberry Pi Zero W 上采集 WiFi 握手用于安全研究
- 观察强化学习 agent 在真实 WiFi 环境中的持续演化
- 多台设备组网协作分信道采集

## 场景标签

`网络安全` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L5:  Pwnagotchi is an A2C-based "AI" leveraging bettercap that learns from its surrounding WiFi environment to maximize 
> L23: **The main difference is Stable Baselines3.** In general, all system components have been reworked, but the key hig

## 星数曲线

```mermaid
xychart-beta
    title "3b1rd/pwnagotchi32-sb 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 23 --> 28
    line [24, 25, 24, 25, 26, 27, 27]
```

2026-12-13 24 → 2026-12-25 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `e109cb3b0170` · [字段定义](../../DATASET.md)*
