# woodfishhhh/obituary

⭐ 135 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/woodfishhhh/obituary) · [官网](https://filetomb.woodfish.site) · 个人维护 · 中文 README

**给 AI 编码代理产生的临时文件设过期与删除防护的本地工具**

FileTomb（原名 Obituary）为临时文件设置寿命：到期后移入同盘 graveyard 并保留 7 天可一键恢复，恢复时不覆盖新文件。提供桌面应用（托盘、右键菜单、Space Radar 体检、月度回顾）与底层开源 obit CLI。面向开发者的能力包括 obit init 接入 30+ AI 编码代理、删除防护拦截 rm -rf/git clean 等命令、Docker/Podman 容器寿命管理。通过安装包、WinGet/Scoop/Homebrew/install.sh 分发，本地存储，数据不出本机。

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

- 到期文件移入同盘 graveyard，默认保留 7 天可恢复且不覆盖新文件
- obit init 接入 30+ AI 编码代理（OBIT.md、Agent Skill、MCP），代理可用 obit mark/mktemp/bury 自行标记
- 删除防护：拦截 rm -rf、git clean、Remove-Item、wsl --unregister 及 Docker/Podman 删除命令并转为 obit 命令
- 基于卷序列号与 128 位文件 ID 跟踪，重命名/移动后的文件仍可被找到

## 适用场景

- 清理 AI 编码代理留在仓库里的调试脚本、日志和截图
- 自动管理下载、桌面、截图及微信/QQ/Telegram/飞书接收目录中的临时文件
- 防止误删：删除命令被替换为进 graveyard 的可恢复操作
- 给临时容器和本地卷设置到期时间

## 场景标签

 · 领域:开发者工具/文件管理

## 证据(README 行号)

> L21: FileTomb gives temporary files and folders a shelf life. Right-click an installer or screenshot, drag files into th
> L36: - **Let the agent tag its own scratch work.** `obit init` connects FileTomb to 30+ AI coding agents (`OBIT.md`, Age

## 星数曲线

```mermaid
xychart-beta
    title "woodfishhhh/obituary 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 108 --> 137
    line [110, 111, 116, 121, 124, 128, 131, 133, 132, 134, 135]
```

2026-11-26 110 → 2026-12-07 135（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d79e75617154` · [字段定义](../../DATASET.md)*
