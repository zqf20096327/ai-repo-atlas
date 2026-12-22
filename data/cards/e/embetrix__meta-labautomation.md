# embetrix/meta-labautomation

⭐ 60 · BitBake · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/embetrix/meta-labautomation) · 组织维护

**为实验室自动化构建嵌入式 Linux 控制器的 Yocto layer**

一个 OpenEmbedded/Yocto layer，用 kas 构建包含实验室自动化功能的 Linux 控制器镜像，覆盖自动烧录与测试、硬件在环（HIL）、仪器控制、真实硬件上的 CI/CD、远程设备访问与安全测试。集成 Robot Framework、Labgrid、UUU、PyVISA 等 flash/测试/电源控制工具，支持 Jenkins/GitLab/GitHub Actions runner 与 Podman。AI 部分通过 MCP 及 Claude Code、Codex CLI 提供实验室自动化的 agent 接入。提供 QEMU 与树莓派 4/5 构建配置，镜像用 bmaptool 烧录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- kas 一条命令构建 QEMU 或树莓派 4/5 镜像，bmaptool 烧录
- 集成烧录调试（UUU/stm32flash/OpenOCD）、电源控制与 PyVISA 仪器控制
- 内置 Jenkins/GitLab/GitHub Actions runner，支持真实硬件上的 CI/CD
- 通过 MCP 供远程 CI 与 AI 测试 agent 接入实验设备

## 适用场景

- 在真实硬件上搭建 CI/CD 流水线做自动烧录与测试
- 构建硬件在环（HIL）测试环境
- 远程控制实验室设备与仪器自动化测量
- 让 AI agent 通过 MCP 操控实验室硬件

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: OpenEmbedded/Yocto layer for building a Linux controller for lab automation and hardware-in-the-loop (HIL) testing.
> L79:  MCP ·
> L17: - AI-assisted lab automation

## 星数曲线

```mermaid
xychart-beta
    title "embetrix/meta-labautomation 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 23 --> 83
    line [28, 78, 48, 59, 60, 59, 60, 60]
```

2026-11-23 28 → 2026-12-22 60（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b835fd883eea` · [字段定义](../../DATASET.md)*
