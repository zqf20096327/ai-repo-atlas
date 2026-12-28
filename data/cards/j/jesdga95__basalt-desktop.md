# jesdga95/basalt-desktop

⭐ 36 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jesdga95/basalt-desktop) · [官网](https://basaltllm.com) · 个人维护

**一键安装配置运行 Basalt 引擎的桌面客户端，本地或远程 GPU 跑 LLM**

用 Rust 与 GPUI 构建的桌面应用，负责安装、配置并运行 Basalt 引擎，可在本机或通过 LAN/SSH 连接的 GPU 机器上运行模型。内含聊天界面（流式输出、分支重发、文件夹内工作）、Agent 循环与工具审批机制、引擎版本切换与自动回滚、存储与 GPU 状态监控，以及部署在 GPU 机器上的 Manager 二进制（下载引擎与模型包、写配置、配对认证）。仅支持 Apple Silicon macOS、x64 Windows/Linux，模型机需 NVIDIA Blackwell GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天可在文件夹内工作，模型编辑与命令需卡片式审批
- 引擎版本一键切换，不健康时自动回滚
- Manager 通过 HTTPS 证书固定与 SPAKE2 配对，验证引擎签名清单
- 自动更新经 Minisign 签名与 SHA-256 校验

## 适用场景

- 在桌面端管理多台 GPU 机器上的本地模型推理
- 在聊天中让 Agent 读写本地文件夹并逐条审批命令
- 在同一界面管理引擎版本、模型文件与缓存

## 场景标签

`推理引擎` `AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Basalt Desktop installs, configures and runs the Basalt engine, either on this
> L46: - **The computer that runs the models:** Linux or Windows on x64, with an NVIDIA Blackwell GPU (RTX 50 series or a
> L50: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "jesdga95/basalt-desktop 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11 --> 38
    line [13, 26, 28, 36]
```

2026-12-25 13 → 2026-12-28 36（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e6e25b503305` · [字段定义](../../DATASET.md)*
