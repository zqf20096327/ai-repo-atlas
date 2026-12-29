# galangsw27/cleanurstb

⭐ 12 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/galangsw27/cleanurstb) · 个人维护

**无 root 解锁运营商 Android TV 机顶盒开发者选项与 ADB 的 CLI**

面向被运营商隐藏开发者选项的 Android TV 机顶盒的 Python CLI（仅标准库，无 pip 安装）：先以只读探测识别 ADB、SysRemote helper、开放端口等既有访问路径，再经最安全路径写入 development_settings_enabled 与 adb_enabled 两个全局设置，可推送 ADB 公钥并验证结果；无路径时输出 TV 端手动操作指引。不执行 root、提权、卸载、刷机或恢复出厂。仓库附 AGENTS.md/PROMPT.md，可由编码代理以一句提示驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条解锁路径：既有 ADB 会话、SysRemote helper（端口 8889）、TV UI 手动指引
- 只读探测、--dry-run 预演与退出码验证机制
- 仅依赖 Python 3.10+ 标准库，无需 pip 安装
- 提供 AGENTS.md/PROMPT.md 供编码代理驱动

## 适用场景

- 给运营商 IPTV 盒子解锁 ADB 以便替换 launcher 或去预装
- 通过 ADB 自动化操作机顶盒、截图
- 由 AI 编码代理按安全流程代为解锁盒

## 场景标签

 · 领域:设备工具/Android TV

## 证据(README 行号)

> L15: **STB Unlock** detects what access already exists, enables the two relevant Android settings through the safest ava
> L40: This repo is built to be driven by a coding agent (OpenCode, Claude Code, Codex, Gemini CLI, Cursor, and anything e

## 星数曲线

```mermaid
xychart-beta
    title "galangsw27/cleanurstb 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 7 --> 13
    line [8, 12, 12]
```

2026-12-27 8 → 2026-12-29 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `abf579eb4719` · [字段定义](../../DATASET.md)*
