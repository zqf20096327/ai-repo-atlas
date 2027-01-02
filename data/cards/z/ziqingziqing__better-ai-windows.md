# ziqingziqing/better-ai-windows

⭐ 43 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ziqingziqing/better-ai-windows) · 个人维护 · 中文 README

**把 Windows 10/11 一次对话升级为适配 AI Coding Agent 的工作站**

面向 Windows 10/11 的环境配置工具集：通过 Rust 编写的 baw.exe（doctor/zone/agent-sync/privacy-gate 四命令）与 6 个 PowerShell 模块脚本，完成 UTF-8 编码修复、Scoop 包管理与黄金 CLI 套件安装、Everything 秒搜配置、块状资产目录树生成、隐私收紧，并把环境规则同步到已装的多个 Coding Agent 配置文件（CLAUDE.md/GEMINI.md/AGENTS.md 等）。所有改动支持 DryRun 预览、幂等重跑、自动备份与回滚；需管理员权限的项汇总为单独脚本。面向在 Windows 上使用 AI Coding Agent 的开发者。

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

- baw.exe 单个 Rust 二进制，零运行时依赖、无需 Python/.NET/Electron
- agent-sync 以标记块方式向多个 Coding Agent 配置同步环境规则，支持回滚
- privacy-gate 扫描密钥、真实路径、局域网 IP、邮箱等开源泄密项
- 全部模块支持 -DryRun 预览、幂等重跑、自动备份与 -Restore/-Rollback 回滚

## 适用场景

- 新装 Windows 开发机后一次性配置编码、包管理与 CLI 工具链
- 多台/多个 Agent 工具间保持一致的本机环境规则
- 开源前扫描仓库中的密钥与个人信息

## 场景标签

 · 领域:开发者工具/系统环境配置

## 证据(README 行号)

> L8: > **让任意 Windows 10/11 电脑，在一次对话里进化成直逼 MacBook、让所有 AI Coding Agent 如鱼得水的满血工作站。**
> L41: - **Rust 核心 `baw.exe`**：`doctor`（体检 + 前后对比报告）、`zone`（块状资产树）、`agent-sync`（多 Agent 规则同步 / 回滚）、`privacy-gate`（防泄密门禁）四合
> L70: |**多 Agent 自动同步**|`baw agent-sync`（`src/agent_sync.rs`）|成对标记块 ` ` 安全同步 `CLAUDE.md`/`GEMINI.md`/`AGENTS.md`/`~/.dsh/

## 星数曲线

```mermaid
xychart-beta
    title "ziqingziqing/better-ai-windows 星数(近 11 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 22 --> 46
    line [24, 31, 35, 37, 38, 40, 41, 43, 44, 43, 43]
```

2026-12-20 24 → 2027-01-02 43（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a1bd024532d1` · [字段定义](../../DATASET.md)*
