# MakeHorizont/antigravity-ssd-shield

⭐ 7 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/MakeHorizont/antigravity-ssd-shield) · 个人维护 · 中文 README

**为 Antigravity 用户审计并缓解 SSD 写放大与 SQLite WAL 磨损**

跨平台 Python 工具，针对 google-antigravity/antigravity-cli 的五个磁盘写入放大来源（32 KiB SQLite 页写入、FTS5 合并、日志 O_TRUNC 重写等）提供审计与缓解：包括 \r 刷新合并、64 KiB 管道上限、离线 WAL TRUNCATE、数据目录 relocate 到副盘、RAM/RAMDisk 流卸载等策略。标准库实现，零第三方依赖，需 Python 3.10+。提供 CLI（audit/install/status/optimize/relocate 等），每个命令支持 --json 与多语言参数；通过 URL 投递方式支持 AI 编码代理自动安装配置，也可手动脚本安装。声明不修改专有二进制、运行中不触碰 SQLite 文件、删除前先做 CRC 校验的 zip 归档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个写入放大引擎的逆向分析与对应缓解策略（audit/optimize/relocate）
- 跨平台卸载：Linux tmpfs、macOS 免 sudo RAMDisk、Windows NTFS Junction 副盘卸载
- 内置 LLMS.txt、AGENTS.md、plugin.json 与 SKILL.md 供编码代理读取安装
- 所有 CLI 命令支持 --json 输出与 6 种界面语言

## 适用场景

- 检查 Antigravity 使用对 SSD 的写入磨损程度
- 把 Antigravity 数据目录迁移到高耐久或外置存储
- 让 AI 编码代理自动完成安装与系统级配置

## 场景标签

 · 领域:系统工具/存储维护

## 证据(README 行号)

> L5: **Cross-platform SSD write-amplification shield, 32 KiB SQLite WAL auditor, and native Antigravity plugin for google
> L18: Drop this URL into **Antigravity**, **Claude Code**, **Codex**, **Cursor**, or **Gemini CLI**:
> L28: Requires **Python 3.10+** (standard library only, **zero third-party dependencies**).

## 星数曲线

```mermaid
xychart-beta
    title "MakeHorizont/antigravity-ssd-shield 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-22"]
    y-axis "stars" 3 --> 8
    line [4, 7, 7]
```

2026-12-16 4 → 2026-12-22 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0c493a8e1820` · [字段定义](../../DATASET.md)*
