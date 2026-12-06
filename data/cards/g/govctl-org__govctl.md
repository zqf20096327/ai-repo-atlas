# govctl-org/govctl

⭐ 281 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/govctl-org/govctl) · [官网](https://govctl-org.github.io/govctl/) · 组织维护

**面向 AI 编码团队的治理即代码 CLI：把 AI 改动纳入可审查流程**

以 Rust 编写的治理即代码 CLI，为使用 AI agent 开发软件的团队提供仓库内的控制平面：治理工件（RFC、ADR、工作项、验证守卫、一致性用例）以带 schema 头的 TOML 文件存于 gov/ 目录，通过稳定的 CLI 命令供人与 agent 操作；提供命令合同、项目级搜索（本地一次性索引）、工作项依赖与执行循环、可执行完成门守卫、需求追溯与只读 TUI。通过 agent doctor/install 向 Claude Code、Codex 安装工作流与钩子，支持存量仓库经 /migrate 增量采纳。安装方式为 cargo install，支持 self-update。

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

- 治理工件以 TOML 文件存于仓库 gov/ 目录，可在 PR 中 diff 与审查
- 验证守卫作为可执行检查在完成门运行，支持显式豁免
- 为 Claude Code 与 Codex 提供官方插件集成（skills、hooks、reviewer agents）
- /migrate 工作流支持在存量仓库中增量引入治理

## 适用场景

- 团队用 Claude Code/Codex 等 agent 做产品开发时保持改动可审查可追溯
- 存量仓库不重写的前提下引入规格与决策治理
- 让 AI 生成的代码通过可执行验证门才算完成

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L17: `govctl` is a governance-as-code CLI for teams using AI to build software seriously.
> L133: govctl agent doctor claude
> L286: - Teams using Claude Code, Codex, Cursor, or similar agents for real product work

## 星数曲线

```mermaid
xychart-beta
    title "govctl-org/govctl 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 275 --> 282
    line [276, 277, 278, 279, 280, 281, 281]
```

2026-11-06 276 → 2026-12-06 281（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a71c72a5974e` · [字段定义](../../DATASET.md)*
