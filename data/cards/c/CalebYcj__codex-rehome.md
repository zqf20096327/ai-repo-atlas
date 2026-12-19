# CalebYcj/codex-rehome

⭐ 475 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/CalebYcj/codex-rehome) · 个人维护 · 中文 README

**Codex Desktop 换机迁移与备份工具，打包代码与对话**

面向 Codex Desktop 用户的桌面迁移工具：换电脑时把项目源码、历史对话和 Skills（含 .codex/skills 与 .agents/skills）打成一个 .rehome 文件，在新电脑上恢复项目目录并更新关联对话的工作路径。支持 Windows 与 macOS 双向迁移及重装前备份，迁移在本机完成，不自动同步。提供导出预览、冲突核对、分批搬运、包校验与迁移记录排查。默认排除 Cookies、.env、私钥、.git、node_modules 等；登录凭据需在新电脑重新配置。桌面版处于 Beta。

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

- 将项目代码、历史对话和 Skills 打包为 .rehome 文件迁移
- 支持 Windows 与 macOS 双向迁移及重装系统前备份
- 导入前核对完整路径与冲突，支持分批搬运与跳过未变化文件
- 默认排除敏感文件（Cookies、.env、私钥等）

## 适用场景

- 换电脑时把 Codex Desktop 项目和历史对话搬到新机器
- 重装系统前备份 Codex 工作区内容
- 在 Windows 和 macOS 之间迁移开发环境

## 场景标签

 · 领域:开发者工具/数据迁移备份

## 证据(README 行号)

> L5: 换电脑时，把 Codex Desktop 的**项目代码、历史对话和 Skills** 一起带走。ReHome Desktop 把你选中的内容打成一个 `.rehome` 文件，在新电脑上恢复项目目录和对话归属。
> L20: 桌面版已内置 ReHome Core 和 Codex Bridge，可直接使用。想让 Agent 执行迁移或做批量备份，可以用 Codex ReHome Skill。

## 星数曲线

```mermaid
xychart-beta
    title "CalebYcj/codex-rehome 星数(近 19 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 444 --> 477
    line [447, 446, 448, 450, 451, 452, 453, 455, 458, 461, 462, 465, 467, 468, 469, 473, 474, 475, 475]
```

2026-11-20 447 → 2026-12-19 475（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `92eea0d0f2d2` · [字段定义](../../DATASET.md)*
