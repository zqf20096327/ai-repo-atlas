# CalebYcj/codex-rehome

⭐ 479 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/CalebYcj/codex-rehome) · 个人维护 · 中文 README

**给换机用户迁移 Codex Desktop 项目、对话与 Skills 的桌面工具**

面向使用 Codex Desktop 的开发者，在换电脑或重装系统前把选中的项目源码、历史对话与 Skills（含 `.codex/skills`、`.agents/skills`）打包为 `.rehome` 文件，在新电脑导入并恢复项目目录与对话归属。支持 Windows 与 macOS 双向迁移，迁移在本机完成，不上传云端。登录凭据不迁移，默认排除 Cookies、`.env`、私钥、`node_modules` 等内容；提供分批导出、校验与冲突核对机制，当前为 Beta 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将项目源码、历史对话与 Skills 打包为单个 `.rehome` 迁移文件
- 支持 Windows 与 macOS 双向及同系统间迁移，全程本机完成
- 导入前预览路径与冲突，默认排除敏感文件（Cookies/私钥/.env 等）
- 内置 Codex ReHome Skill，可让 Agent 执行迁移或批量备份

## 适用场景

- 换新电脑时带走 Codex Desktop 的项目代码和历史对话
- 重装系统前备份当前 Codex 数据
- 在 Mac 与 Windows 之间迁移开发环境

## 场景标签

 · 领域:开发者工具/数据迁移

## 证据(README 行号)

> L5: 换电脑时，把 Codex Desktop 的**项目代码、历史对话和 Skills** 一起带走。ReHome Desktop 把你选中的内容打成一个 `.rehome` 文件，在新电脑上恢复项目目录和对话归属。
> L22: 桌面版已内置 ReHome Core 和 Codex Bridge，可直接使用。想让 Agent 执行迁移或做批量备份，可以用 Codex ReHome Skill。

## 星数曲线

```mermaid
xychart-beta
    title "CalebYcj/codex-rehome 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 450 --> 481
    line [452, 453, 455, 458, 461, 462, 465, 467, 468, 469, 473, 474, 475, 476, 477, 478, 479, 479]
```

2026-11-28 452 → 2026-12-27 479（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `891bba5f0656` · [字段定义](../../DATASET.md)*
