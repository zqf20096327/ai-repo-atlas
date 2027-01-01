# jesdga95/basalt-desktop

⭐ 67 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jesdga95/basalt-desktop) · [官网](https://basaltllm.com) · 个人维护

**安装、配置并运行 Basalt 引擎的桌面客户端**

Rust/GPUI 编写的桌面应用，用于在本机或远程 GPU 机器上安装、配置、运行 Basalt 引擎：内置聊天界面（Ask/Plan/Auto 模式、文件夹工作区、编辑需审批）、引擎版本并列切换与健康检查回滚、存储与 GPU/RAM/CPU 监控。配套 Manager 二进制部署到 GPU 机器，负责读硬件、下载引擎与模型包、写配置并回传状态；支持本机配对、LAN mDNS 发现与 SSH 安装，配对经 SPAKE2，发布包经 Minisign 签名验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天支持 Ask/Plan/Auto 三模式，文件编辑与命令需逐条审批
- 引擎多版本并列，切换前检查配置、不健康自动回滚
- Manager 通过 HTTPS 固定证书 + SPAKE2 配对管理远程 GPU 机器
- 发布与更新均校验 Minisign 签名与 SHA-256

## 适用场景

- 在带 NVIDIA Blackwell GPU 的机器上运行本地模型并在桌面端对话
- 通过 SSH/LAN 让桌面应用控制远程 GPU 服务器上的推理引擎
- 在聊天中对 AI 的文件编辑逐条批准或拒绝

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Basalt Desktop installs, configures and runs the Basalt engine, either on this
> L28: - **The Manager** (`manager/`, Rust) is one small binary on each GPU machine, for Linux and Windows. It reads the

## 星数曲线

```mermaid
xychart-beta
    title "jesdga95/basalt-desktop 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 8 --> 72
    line [13, 26, 28, 36, 51, 58, 67]
```

2026-12-25 13 → 2027-01-01 67（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `56b316fea175` · [字段定义](../../DATASET.md)*
