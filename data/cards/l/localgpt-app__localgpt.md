# localgpt-app/localgpt

⭐ 1,135 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/localgpt-app/localgpt) · [官网](https://localgpt.app/) · 个人维护

**把文档/歌曲/剧本变成可行走 3D 世界、供 coding agent 协同编辑的桌面应用**

基于 Rust 与 Bevy 的桌面应用，将 Markdown 文档、歌曲或剧本生成 .world 格式的三维场景包，用户与自带 coding agent（通过 MCP 或本地 API）共同编辑。核心机制是 Open World Format：世界状态为操作日志的折叠，每次改动被记录、归属、可撤销、可分支，并支持 Git 提交、LAN/relay 协作与回放。应用本身不运行模型、不持有密钥；另提供 previs 流水线（剧本转分镜板与镜头清单，确定性、无模型）与 CLI 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Open World Format：manifest.json + ops.jsonl 操作日志，改动可归属、撤销、分支
- 88 个 MCP 工具，可通过 shim 接入任意 MCP agent 驱动窗口
- Previs：PDF/Final Draft/Fountain/Markdown 剧本确定性生成分镜板与镜头清单
- CLI 提供 cargo/npm/Homebrew 三种安装，含 headless 模式与 CI 用法

## 适用场景

- 把剧本或文档变成可漫游、可由 agent 修改的 3D 场景
- 电影预可视化：生成分镜板与镜头清单并让 agent 迭代修订
- 多人/多 agent 在同一世界包上协作编辑并回放制作过程

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: **A desktop app where a document, a song, a screenplay or a prompt becomes a `.world` you can walk through, with yo
> L38: `localgpt-app` is Gen's world rendered by Bevy into native eframe/egui panels (`crates/app/src/shell`), with your o

## 星数曲线

```mermaid
xychart-beta
    title "localgpt-app/localgpt 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 1124 --> 1136
    line [1125, 1126, 1127, 1128, 1129, 1130, 1132, 1133, 1134, 1133, 1134, 1133, 1135]
```

2026-11-07 1,125 → 2026-12-07 1,135（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `eff7823e7b6d` · [字段定义](../../DATASET.md)*
