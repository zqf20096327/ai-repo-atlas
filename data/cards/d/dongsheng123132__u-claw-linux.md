# dongsheng123132/u-claw-linux

⭐ 15 · PowerShell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/dongsheng123132/u-claw-linux) · [官网](https://www.hequbing.com/projects/u-claw-linux) · 个人维护 · 中文 README

**可启动 Linux USB 盘：让任意 x86_64 电脑开机即用 OpenClaw AI 助手**

提供 4 个 PowerShell 脚本制作可启动 U 盘：用 Ventoy 1.0.99 写入引导、从国内镜像下载 Ubuntu 24.04 ISO、创建 casper-rw ext4 持久化镜像、拷贝到 U 盘。目标电脑从 USB 启动进入 Ubuntu 桌面后，运行自包含的 setup-openclaw.sh 联网安装 Node.js 与 OpenClaw AI 助手并生成桌面图标。数据与已装软件经持久化镜像重启保留；AI 推理在云端，本地仅运行网关（端口 18789-18799）。制作需 Windows 10/11 与 32GB+ U 盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ventoy 方案免烧录，ISO 直接放入即可启动
- casper-rw 持久化镜像使 Live USB 数据重启保留
- 安装脚本完全自包含，国内镜像优先（清华/阿里/中科大）
- 内置 6 家模型配置说明（DeepSeek/Kimi/Qwen/GLM/MiniMax/豆包）

## 适用场景

- 在无系统或低配的电脑上临时获得 AI 助手环境
- 随身携带可启动 U 盘，在任何 x86_64 电脑上使用同一套 AI 配置
- 教学或演示场景快速分发统一的 Ubuntu AI 环境

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L33: - 一键安装 OpenClaw AI 助手，桌面图标双击即用
> L160: |6|安装 OpenClaw|`npm install openclaw` + QQ 插件|
> L280:  - AI 推理在云端，本地只跑网关，所以 AI 对话速度不受影响

## 星数曲线

```mermaid
xychart-beta
    title "dongsheng123132/u-claw-linux 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-13", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9bf7ec400ce4` · [字段定义](../../DATASET.md)*
