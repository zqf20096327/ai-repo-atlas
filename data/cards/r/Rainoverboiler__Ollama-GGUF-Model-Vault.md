# Rainoverboiler/Ollama-GGUF-Model-Vault

⭐ 13 · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Rainoverboiler/Ollama-GGUF-Model-Vault) · 个人维护

**Windows 下管理 Ollama GGUF 模型存储与环境变量的便携工具**

面向 Windows 10/11 的本地实用程序：检视已安装的 GGUF 模型，将多 GB 模型权重迁移到次要 NVMe 盘，并管理 Ollama 环境变量；每次改动前自动创建备份快照（.reg/.zip/配置副本）以支持一键回滚。以单一文件夹便携形式分发（解压后运行 exe），完全本地运行、无账号登录与遥测；因无商业代码签名证书，首次运行可能触发 SmartScreen 提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检视已安装 GGUF 模型并批量迁移模型权重到次要 NVMe 盘
- 管理 Ollama 环境变量，改动前自动备份快照、一键回滚
- 便携单文件夹部署，解压即运行，无需安装器
- 完全本地运行，声明零遥测、零账号

## 适用场景

- 把多 GB 的本地模型权重挪到其他 NVMe 盘腾出系统盘空间
- 调整 Ollama 环境变量时保留可回滚的备份快照
- 在离线环境下管理本地 GGUF 模型文件

## 场景标签

 · 领域:LLM 基础设施/本地模型管理

## 证据(README 行号)

> L8:  🤖 Ollama & GGUF Local Model Storage Manager for Windows (2026)
> L10:  Inspect installed GGUF models, move multi-GB model weights onto secondary NVMe drives, and manage Ollama env vars.
> L33: Creates automatic pre-change backup snapshots (`.reg` / `.zip` / config copies) so every tweak or batch operation i

## 星数曲线

```mermaid
xychart-beta
    title "Rainoverboiler/Ollama-GGUF-Model-Vault 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 12 --> 21
    line [20, 19, 18, 13, 13]
```

2026-12-14 20 → 2026-12-26 13（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `3f13cba1e13d` · [字段定义](../../DATASET.md)*
