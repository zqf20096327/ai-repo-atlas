# ythx-101/lan-control

⭐ 28 · Python · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/ythx-101/lan-control) · 个人维护 · 中文 README

**本地优先的局域网设备发现与控制 CLI，兼作 AI Agent 技能**

一个本地优先的 Python 命令行工具，同时以 OpenClaw agent skill 形式提供。通过路由器 SSH 读取 DHCP 租约或本机 ARP 缓存发现局域网设备，用社区 YAML 档案识别设备，并控制 OpenWrt/GL.iNet 路由器、LG webOS 电视、BroadLink 红外遥控与空调、安卓电视盒（ADB）及 ESP32 电子墨水屏。discover/devices/control 等命令输出 JSON 供 AI Agent 调用，日志走 stderr。无云端调用、无常驻服务，macOS/Linux 运行，添加设备支持只需新增 YAML 文件并提交 PR。不适用于自动化规则、图形界面、云远程访问与 Zigbee/Z-Wave。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多方法设备发现：路由器 SSH DHCP → 本机 ARP 兜底，无需路由器 SSH 也可列出设备
- 零配置自动发现路由器与设备，JSON 输出面向 AI Agent
- YAML 档案驱动：新增设备类型只需添加一个 YAML 文件，无需改代码
- 支持 OpenWrt/GL.iNet、LG webOS、BroadLink IR、安卓盒子的多协议控制

## 适用场景

- 用命令行列出家里局域网的所有设备并排查网络问题
- 不用云端账号控制 LG 电视、空调和安卓电视盒
- 让 AI Agent 通过 JSON 输出调用设备控制命令
- 通过提交 YAML 档案为新设备添加支持

## 场景标签

 · 领域:智能家居/网络工具

## 证据(README 行号)

> L3: **lan-control** is a local-first Python CLI (and OpenClaw agent skill) for people who want to control smart home dev
> L11: lan-control 是一个本地优先、无需云端的局域网设备发现与智能家居控制命令行工具，同时也是 AI Agent 技能（OpenClaw skill）。它通过路由器 SSH 读取 DHCP 租约（或本机 ARP 兜底）发现局域
> L184: Yes. It is an OpenClaw skill (see SKILL.md), and `control` prints JSON to stdout.

## 星数曲线

```mermaid
xychart-beta
    title "ythx-101/lan-control 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-23 28 → 2026-12-22 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `16976846f24c` · [字段定义](../../DATASET.md)*
