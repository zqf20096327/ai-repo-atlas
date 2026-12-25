# woodfishhhh/obituary

⭐ 169 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/woodfishhhh/obituary) · [官网](https://filetomb.woodfish.site) · 个人维护 · 中文 README

**为 AI 编码代理产生的临时文件设过期与删除保护的工具**

由桌面应用与 `obit` CLI 组成的文件生命周期管理工具：为临时文件设定保质期，到期移入同盘 graveyard 并保留 7 天可一键恢复（不覆盖新文件）；提供右键菜单、自动过期规则（下载/桌面/截图/微信/QQ 等接收目录）、Space Radar 扫描、按卷序列号+文件 ID 追踪（改名移动仍可识别）。面向开发者的部分：`obit init` 接入 30+ 编码代理（OBIT.md/Skill/MCP）、删除守卫拦截 rm -rf/git clean 等命令、容器临时寿命管理。数据纯本地，支持 Win/macOS/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 过期文件入 graveyard 保留 7 天，obit resurrect 原路径恢复且不覆盖新文件
- 删除守卫拦截代理的 rm -rf、git clean 及 Docker/Podman 数据删除命令
- obit init 连接 30+ 编码代理：obit mark/mktemp/bury 标记临时产物
- 按卷序列号与 128 位文件 ID 追踪，改名移动不影响识别

## 适用场景

- 清理 AI 编码代理在仓库里留下的调试脚本、日志与截图
- 防止代理的一次误删（rm -rf / git clean）导致文件永久丢失
- 为下载、桌面、截图目录设置自动过期与一键恢复
- 给临时 Docker/Podman 容器设寿命，到期自动停止

## 场景标签

 · 领域:开发者工具/文件管理

## 证据(README 行号)

> L21: FileTomb gives temporary files and folders a shelf life. Right-click an installer or screenshot, drag files into th
> L32: ## For developers and AI agents
> L36: - **Let the agent tag its own scratch work.** `obit init` connects FileTomb to 30+ AI coding agents (`OBIT.md`, Age

## 星数曲线

```mermaid
xychart-beta
    title "woodfishhhh/obituary 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 103 --> 190
    line [110, 111, 116, 121, 124, 128, 131, 133, 132, 134, 135, 139, 151, 159, 164, 165, 171, 177, 183, 181, 176, 174, 170, 169, 169]
```

2026-11-26 110 → 2026-12-25 169（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fe761eff5078` · [字段定义](../../DATASET.md)*
