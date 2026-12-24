# BenjiTrapp/TrashPandaPaws

⭐ 30 · Python · GPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/BenjiTrapp/TrashPandaPaws) · [官网](https://benjitrapp.github.io/trashpandapaws-network-implant/) · 个人维护

**红队以太网植入设备：RPi4 内联分路器+C2，可选 LLM 自动化**

基于 Raspberry Pi 4 / CM4 与自制 PCB HAT 的内联以太网分路器，运行 ParrotOS，为授权渗透测试提供透明流量捕获与远程 C2。伪装为 Cisco IP Phone 或 HP 打印机，提供 5 条 C2 通道（HTTPS/SMB/UDP/gsocket/DNS）自动回退、AES-256-GCM 加密、802.1X NAC 绕过、反向 SOCKS 隧道与 5 层持久化。beacon 仅用 Python 标准库、零外部依赖。操作端为 Flask 团队服务器 GUI，含可选 LLM agent 模式（八阶段行动、fail-closed 范围、provider 链）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种构建变体：Lite 现成件、v1 Pi4+HAT、v2 CM4 载板
- 5 条 C2 通道与自动回退，全通道 AES-256-GCM
- 纯 stdlib beacon，1–6 层 zlib+base64 混淆
- GUI 内可选 LLM agent 模式，八项不可逆操作直接拒绝

## 适用场景

- 授权渗透测试中在目标网络内联网做隐蔽 C2
- 红队培训与实验环境的 PoC 演示
- 通过 SOCKS 隧道在目标网络内运行 nmap/浏览器
- 在 GUI 中用 agent 模式编排自动化行动并留报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: Red Team network hardware implant built on a Raspberry Pi 4 with a custom PCB HAT,
> L46: |**Automated Attack**|Optional LLM agent mode inside the operator GUI: eight-phase campaigns, a gate where eight ir

## 星数曲线

```mermaid
xychart-beta
    title "BenjiTrapp/TrashPandaPaws 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 19 --> 31
    line [20, 21, 22, 23, 24, 27, 28, 29, 30, 30]
```

2026-11-25 20 → 2026-12-24 30（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `77678676944a` · [字段定义](../../DATASET.md)*
