# gordonfu/hermes-win7

⭐ 7 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/gordonfu/hermes-win7) · [官网](https://gordonfu.github.io/hermes-win7/) · 个人维护

**把 Hermes Agent 便携移植到 Windows 7 SP1 x64 的非官方打包**

Hermes Agent（NousResearch，MIT 许可）的非官方便携移植版，面向无法升级离开 Windows 7 的旧机器：仪器上位机、测试台、POS、老笔记本等。打包为自包含目录，解压后双击 Start-Hermes.bat 即可运行，无需安装器、管理员权限或 Python/Node 配置，删除目录即完全还原。附带配置向导、环境健康检查与控制台/DLL 诊断脚本；所有 Win7 兼容性修复记录在 LIMITATIONS.txt。需预装微软 KB3063858 更新。当前为 v0.1.0-beta.1，与 Nous Research 无隶属关系。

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

- 免安装便携目录，文件夹外零写入，删除即还原
- 内置 Win7 定版运行时：Python 3.12、Node 20、PortableGit、Supermium 等
- 提供 Setup 向导、Doctor 健康检查与控制台/DLL 两套诊断脚本
- 兼容性修复（控制台崩溃、DLL 冲突、缺失 Win8+ API）逐条记录于 LIMITATIONS.txt

## 适用场景

- 让被仪器或 POS 软件锁死在 Win7 的机器运行 AI agent
- 在不能动系统的旧设备上零侵入试用 agent
- 自己移植现代软件到旧版 Windows 时参考其修复记录

## 场景标签

 · 领域:遗留系统移植/AI Agent 运行

## 证据(README 行号)

> L12: Linux. This backport makes it run on stock **Windows 7 SP1 x64**, packaged
> L13: as one portable folder: unzip, double-click `Start-Hermes.bat`, and you're
> L30: Based on Hermes Agent v2026.9.24 (upstream v0.21.5, commit f97608f); see

## 星数曲线

```mermaid
xychart-beta
    title "gordonfu/hermes-win7 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-10 5 → 2027-01-02 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `7b888f3af074` · [字段定义](../../DATASET.md)*
