# woodfishhhh/obituary

⭐ 183 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/woodfishhhh/obituary) · [官网](https://filetomb.woodfish.site) · 个人维护 · 中文 README

**给临时文件设定寿命的本地工具，可让 AI coding agent 自行标记其产物**

FileTomb（前身 Obituary）为临时文件/文件夹提供生命周期管理：注册到期时间、到期移入同盘 graveyard、默认保留 7 天可恢复，超期后 purge 才真正删除。桌面应用支持右键菜单、Downloads/Desktop/截图/微信 QQ 等应用接收目录的自动过期规则、Space Radar 只读扫描与月度回顾；底层 CLI `obit` 提供 delete guard（拦截 rm -rf、git clean 等替换为可恢复的 obit 命令），并可经 `obit init` 接入 30+ AI coding agent，由 agent 用 obit mark/mktemp/bury 标记自己产生的临时文件。支持 Windows/macOS/Linux，纯本地存储。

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

- 到期文件进 graveyard 保留 7 天，恢复时不覆盖新文件
- delete guard 拦截 rm -rf / git clean / docker volume rm 等删除命令
- obit init 接入 30+ AI coding agent（OBIT.md、Agent Skill、MCP）
- 按卷序列号+128 位文件 ID 追踪，改名移动仍可定位

## 适用场景

- 清理 AI agent 留在仓库里的调试脚本、日志与截图
- 自动给 Downloads、截图和应用接收目录的文件设定到期时间
- 防止 agent 的误删操作造成不可恢复的损失
- 给临时 Docker/Podman/nerdctl 容器设定寿命

## 场景标签

 · 领域:文件管理/开发者工具

## 证据(README 行号)

> L21: FileTomb gives temporary files and folders a shelf life. Right-click an installer or screenshot, drag files into th
> L36: - **Let the agent tag its own scratch work.** `obit init` connects FileTomb to 30+ AI coding agents (`OBIT.md`, Age
> L37: - **Delete guard against a single bad `rm -rf`.** With the delete guard enabled, an agent's `rm -rf`, `git clean`, 

## 星数曲线

```mermaid
xychart-beta
    title "woodfishhhh/obituary 星数(近 19 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 103 --> 190
    line [110, 111, 116, 121, 124, 128, 131, 133, 132, 134, 135, 139, 151, 159, 164, 165, 171, 177, 183]
```

2026-11-26 110 → 2026-12-17 183（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `13d6041190fa` · [字段定义](../../DATASET.md)*
