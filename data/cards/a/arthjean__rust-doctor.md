# arthjean/rust-doctor

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/arthjean/rust-doctor) · [官网](rust-doctor.com) · 个人维护

**面向 Cargo 工作区的 Rust 代码审计工具：142 条规则打分并驱动 agent 修复**

以 142 条策展规则扫描任意 Cargo 工作区，覆盖安全、正确性、可靠性、性能、可维护性与依赖六个维度，输出百分制评分与优先修复建议；完全本地运行，不建网络连接、不上传、无遥测。安装方式包括 npx 快速运行、cargo-binstall 预编译二进制与 crates.io 源码编译。`setup` 命令检测 PATH 上的 Claude Code/Codex/Cursor，生成技能文件、git pre-commit 钩子与 agent 回合末钩子形成修复闭环；另提供 GitHub Actions 的 CI 审查，仅对变更引入的问题阻断。MIT OR Apache-2.0 双许可。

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

- 142 条规则六维度扫描，输出百分制评分与前三优先修复项
- setup 自动检测 Claude Code/Codex/Cursor 并写入技能与钩子，形成扫描-修复闭环
- pre-commit 与 CI 仅对新增问题阻断，不波及存量
- 自带无 HTTP 客户端，全本地运行无遥测

## 适用场景

- 在编码 agent 修复 Rust 代码后自动复检并按优先级驱动修复
- CI 中只审查 pull request 新引入的问题
- 本地离线审计受信任的 Cargo 工作区

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L8: Rust Doctor scans your Cargo workspace with 142 curated rules and finds issues across security, correctness, reliabi
> L42: Once you have an audit, set up the loop so your coding agent fixes what it found. The skill teaches it which findin
> L48: This detects Claude Code, Codex and Cursor from their commands on `PATH` and their project directories, then writes

## 星数曲线

```mermaid
xychart-beta
    title "arthjean/rust-doctor 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 22 --> 29
    line [23, 25, 24, 25, 26, 27, 28, 28]
```

2026-11-25 23 → 2026-12-24 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6c98b8ec3a69` · [字段定义](../../DATASET.md)*
