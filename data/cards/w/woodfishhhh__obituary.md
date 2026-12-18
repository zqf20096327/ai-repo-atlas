# woodfishhhh/obituary

⭐ 181 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/woodfishhhh/obituary) · [官网](https://filetomb.woodfish.site) · 个人维护 · 中文 README

**给 AI agent 产生的临时文件设置过期与可恢复删除的本地工具**

FileTomb 为临时文件（下载、截图、AI agent 写下的调试脚本与日志）提供生命周期管理：通过 obit CLI 或右键菜单登记文件、到期后移入同盘 graveyard，默认保留 7 天可一键恢复，之后才真正清除。通过 obit init 连接 30+ AI 编码 agent，让 agent 为自己的产物标记寿命；删除守卫拦截 rm -rf 等命令并转为可恢复的 obit 命令。提供 Windows/macOS/Linux 桌面安装包与 WinGet/Scoop/Homebrew 安装方式，纯本地存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 到期文件移入同盘 graveyard，默认 7 天可恢复，不覆盖新文件
- obit init 连接 30+ AI 编码 agent（OBIT.md、Agent Skill、MCP）
- 删除守卫拦截 rm -rf / git clean / docker volume rm 等破坏性命令
- 按卷序列号与 128-bit 文件 ID 跟踪，改名移动仍可识别

## 适用场景

- 清理 AI agent 留下的临时文件
- 误删恢复

## 场景标签

 · 领域:文件管理/开发工具

## 证据(README 行号)

> L21: FileTomb gives temporary files and folders a shelf life. Right-click an installer or screenshot, drag files into th
> L36: - **Let the agent tag its own scratch work.** `obit init` connects FileTomb to 30+ AI coding agents (`OBIT.md`, Age

## 星数曲线

```mermaid
xychart-beta
    title "woodfishhhh/obituary 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 103 --> 190
    line [110, 111, 116, 121, 124, 128, 131, 133, 132, 134, 135, 139, 151, 159, 164, 165, 171, 177, 183, 181]
```

2026-11-26 110 → 2026-12-18 181（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `efa1ac612af5` · [字段定义](../../DATASET.md)*
