# tebjan/autobahn

⭐ 37 · Python · 推送 2026-12-31 · [GitHub](https://github.com/tebjan/autobahn) · [官网](https://autolocal.app/) · 组织维护

**本地 AI 工作站应用：自动扫描硬件并下载适配的本地模型**

Autobahn 是一个面向 Windows、macOS 和 Linux 的桌面应用，安装后扫描用户机器，选择可在该硬件上运行的模型并下载针对硬件优化过的版本，定位为本地 AI 工作站与个人助手。项目宣称其优化 agent 持续编写 GPU 内核，每个新版本在速度、内存和精度上有改动。当前发布处于 Alpha 阶段，通过 Releases 页面下载安装包，问题反馈通过 Discord 进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 安装后扫描机器硬件，自动挑选并下载可运行的模型
- 覆盖 Windows (x64)、Linux (x64)、macOS 三平台安装包
- 持续优化机制：优化 agent 编写 GPU 内核并定期发布新版本

## 适用场景

- 在本机搭建本地推理环境并自动匹配硬件可运行的模型
- 在 Windows/Linux/macOS 桌面上使用本地 AI 助手
- 参与 Alpha 测试并反馈使用问题

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  Autobahn makes your computer the most productive local AI workstation.
> L11:  Get things done on your machine, powered by the fastest AI inference engine on Windows, macOS and Linux.
> L43: After installation, Autobahn scans your machine, picks the

## 星数曲线

```mermaid
xychart-beta
    title "tebjan/autobahn 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 38
    line [21, 22, 24, 31, 33, 37]
```

2026-12-24 21 → 2027-01-01 37（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `90dd4287a17a` · [字段定义](../../DATASET.md)*
