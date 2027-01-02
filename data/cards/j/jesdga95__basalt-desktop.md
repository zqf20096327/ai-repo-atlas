# jesdga95/basalt-desktop

⭐ 73 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jesdga95/basalt-desktop) · [官网](https://basaltllm.com) · 个人维护

**一键安装、配置并运行 Basalt 引擎的桌面客户端**

Rust/GPUI 编写的桌面应用，用于在本机或远程 GPU 机器上安装、配置、运行 Basalt 推理引擎。应用内含聊天界面（Ask/Plan/Auto 三模式、文件夹工作区、diff 审批卡）、模型与引擎版本切换（失败自动回滚）、存储与 GPU/RAM 监控；配套 Manager 小程序部署在 GPU 机器上，负责读硬件、下载模型包、写配置并经 HTTPS 固定证书配对。限制：模型机需 NVIDIA Blackwell GPU，安装包未经系统代码签名，首次启动需手动放行。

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

- 聊天支持 Ask/Plan/Auto 模式，文件编辑以 diff 卡片等待审批
- 引擎版本并列共存，切换前检查配置、失败自动回滚
- Manager 经 mDNS 发现、SPAKE2 配码配对、签名清单校验更新
- 自动检查更新并校验 Minisign 签名与 SHA-256

## 适用场景

- 在远程 GPU 机器上跑模型，本地电脑当聊天客户端
- 聊天中让模型读写文件夹并用审批卡控制改动
- 多台机器通过 LAN 或 SSH 接入并统一管理模型

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Basalt Desktop installs, configures and runs the Basalt engine, either on this
> L20: - **Engine versions** sit side by side. The Engine page lists every release, and one click plus a confirm switches 
> L31: - **The Manager** (`manager/`, Rust) is one small binary on each GPU machine, for Linux and Windows. It reads the

## 星数曲线

```mermaid
xychart-beta
    title "jesdga95/basalt-desktop 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 72
    line [13, 26, 28, 36, 51, 58, 67, 67]
```

2026-12-25 13 → 2027-01-02 67（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e9d943568e26` · [字段定义](../../DATASET.md)*
