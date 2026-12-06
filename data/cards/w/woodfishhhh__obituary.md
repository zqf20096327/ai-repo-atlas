# woodfishhhh/obituary

⭐ 134 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/woodfishhhh/obituary) · [官网](https://filetomb.woodfish.site) · 个人维护 · 中文 README

**给 AI 编码代理产生的临时文件设寿命并防误删的本地工具**

FileTomb（原 Obituary）为临时文件设置到期时间：到期后移入同盘 graveyard 并保留 7 天可一键恢复，恢复时不覆盖新文件。桌面端提供右键菜单、拖拽小窗、托盘与 Downloads/Desktop/截图目录自动清理策略；底层 `obit` CLI 面向开发者与 30+ AI 编码代理，代理可通过 `obit init` 接入（OBIT.md/Agent Skill/MCP），自行给产物标寿命，删除守卫拦截 rm -rf、git clean 等命令改为入墓，并支持给 Docker/Podman/nerdctl 容器设寿命。删除记录用卷序列号与 128 位文件 ID 追踪。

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

- 到期入 graveyard、7 天内可恢复且不覆盖新文件，按文件 ID 而非名称追踪
- 删除守卫拦截 rm -rf、git clean、docker compose down -v 等破坏性命令并替换为 obit 命令
- obit init 连接 30+ AI 编码代理，代理可自标寿命、取临时目录、恢复误埋文件
- 支持管理 Docker/Podman/nerdctl 临时容器与 Docker 本地卷的生命周期

## 适用场景

- 清理 AI 编码代理留在仓库里的调试脚本、日志和截图
- 安装包、桌面文件、截图按规则自动到期清理
- 防止代理或脚本误删文件，保留 7 天反悔窗口
- 给临时容器设寿命自动停用与回收

## 场景标签

 · 领域:开发工具/文件管理

## 证据(README 行号)

> L21: FileTomb gives temporary files and folders a shelf life. Right-click an installer or screenshot, drag files into th
> L36: - **Let the agent tag its own scratch work.** `obit init` connects FileTomb to 30+ AI coding agents (`OBIT.md`, Age

## 星数曲线

```mermaid
xychart-beta
    title "woodfishhhh/obituary 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 108 --> 136
    line [110, 111, 116, 121, 124, 128, 131, 133, 132, 134]
```

2026-11-26 110 → 2026-12-06 134（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `0ea344329a56` · [字段定义](../../DATASET.md)*
