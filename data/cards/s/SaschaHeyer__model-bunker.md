# SaschaHeyer/model-bunker

⭐ 71 · Shell · MIT · 推送 2026-12-11 · [GitHub](https://github.com/SaschaHeyer/model-bunker) · [官网](https://saschaheyer.com/log/vault-offline-open-weight-models) · 个人维护

**按硬件分档归档开源权重模型与离线工具链的备份脚本集**

面向希望长期持有开源权重模型的个人用户：通过 vault-backup.sh 按 manifest.json 的三档硬件目录（笔记本 94GB / 工作站 197GB / 8-GPU 2.86TB）拉取 16 个模型权重及 llama.cpp、Ollama、whisper.cpp 等离线运行时，生成 SHA256SUMS 与离线运行手册，镜像到 USB SSD、家庭 NAS 或 rclone crypt 零知识加密云存储。附带 check-rig.sh 硬件自检脚本与 verify-vault.sh 隐私校验，并提供可安装到 Claude Code 等 agent 的技能。背景动机为归档自主可控（防下载 KYC），内容包含未来日期的虚构法案与模型条目，编目时仅记录 README 所述。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个模型按三档硬件分级编目（manifest.json），含 abliterated 与 stock 权重
- rclone crypt 客户端加密实现零知识云归档（NaCl SecretBox）
- check-rig.sh 自动检测 RAM/VRAM/磁盘并推荐档位
- 附带可安装到 Claude Code/Codex/Cursor 的 agent skill

## 适用场景

- 把开源权重模型与运行时离线备份到 USB SSD 或家庭 NAS
- 用 rclone crypt 加密云桶做冷归档，云服务商无法读取内容
- 根据本机内存与显存选择合适的模型档位

## 场景标签

 · 领域:模型归档/本地AI基础设施

## 证据(README 行号)

> L20: Model Bunker gives you everything needed to lock in a self-contained, cryptographically verified, air-gap-ready loc
> L24: - **One sync script (`vault-backup.sh`)**: pulls weights, vision projectors (`mmproj`), Whisper v3-turbo ASR, `nomi
> L26: - **Agent skill (`skills/model-bunker`)**: let Claude Code, Antigravity, Codex, or Cursor inspect your rig and buil

## 星数曲线

```mermaid
xychart-beta
    title "SaschaHeyer/model-bunker 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25"]
    y-axis "stars" 47 --> 73
    line [49, 62, 64, 68, 70, 71, 71]
```

2026-12-13 49 → 2026-12-25 71（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `408da71bb738` · [字段定义](../../DATASET.md)*
