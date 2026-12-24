# gxxHuang/OpenMinis-pojia

⭐ 3 · Shell · MIT · 推送 2026-12-02 · [GitHub](https://github.com/gxxHuang/OpenMinis-pojia) · 个人维护 · 中文 README

**给 Minis 移动端 Agent 安装提示层/技能文件的脚本**

面向 Minis（iOS/Android）终端 App 的 Shell 安装脚本：通过一条 curl|sh 命令向 App 沙箱内的 memory 与 skills 目录写入 SOUL.md、GLOBAL.md 及 4 个 SKILL.md 文件，为 Agent 增加人格层与技能。不越狱、不重签、不改二进制，只改数据目录中的文本文件。提供 status/verify/revert 三个子命令、环境变量配置、挂载检查与回滚；iOS 经 iSH、Android 经 PRoot 的 Alpine aarch64 沙箱运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 curl|sh 命令安装 6 个提示层/技能文件，含回滚与校验子命令
- iOS（iSH）与 Android（PRoot）共用同一份脚本
- 写入前校验挂载状态，避开 Android 会话隔离与 token 上限截断问题
- 纯 Shell 实现，MIT 许可

## 适用场景

- 为 Minis App 里的 Agent 更换人格与技能配置
- 安装后自检或卸载还原 App 数据目录的改动

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L1: # 在 Minis 终端跑一行命令，就能给 Agent 破甲
> L32: |SOUL.md|`/var/minis/memory/SOUL.md`|36 行 / 1,189 字|
> L60: |iOS|iSH（Alpine aarch64）|通过|

## 星数曲线

```mermaid
xychart-beta
    title "gxxHuang/OpenMinis-pojia 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fa5fe1fedd5c` · [字段定义](../../DATASET.md)*
