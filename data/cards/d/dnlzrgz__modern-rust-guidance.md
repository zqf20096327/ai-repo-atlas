# dnlzrgz/modern-rust-guidance

⭐ 3 · Rust · MIT · 推送 2026-11-26 · [GitHub](https://github.com/dnlzrgz/modern-rust-guidance) · 个人维护

**让 AI 编码 agent 写出现代 Rust 的 Agent Skill 指南集**

以 Agent Skill 文件夹形式分发的 Rust 编写指南：内置 33 篇指南（std/性能/测试/生态四类），每篇标注所需最低 Rust 版本与对应 clippy lint，代码片段均通过编译校验；agent 使用时先探测项目 MSRV，再读取匹配指南并运行检查。附带可选的 mrg CLI 用于搜索指南和整库审计，无依赖、无网络调用。全部内容由 AI 生成，作者声明可能有错误。仅覆盖标准库，不含 async/tokio、第三方 crate 与 unsafe 审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 33 篇指南按 std/性能/测试/生态四类组织，标注 MSRV 与 clippy lint
- 每篇代码片段均经 rustc 编译校验
- 可选 mrg CLI 提供指南搜索与整库审计，无依赖无网络调用
- 兼容 Claude Code、Codex CLI、Gemini CLI 等多种 agent 的 skills 目录

## 适用场景

- 让 AI 编码 agent 按项目 MSRV 使用当前 Rust 惯用法
- 审查代码中过时的 Rust 写法并替换为新惯用法
- 为 crate 补充测试时参考现代测试实践指南

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An Agent Skill that helps AI coding agents write **current** Rust instead of the older Rust they learned from.
> L14: - **33 guides**: 29 topic guides plus 4 overview guides (one per category).
> L30: The skill is the folder `skills/modern-rust-guidance/`. Put it in your agent's skills directory.

## 星数曲线

```mermaid
xychart-beta
    title "dnlzrgz/modern-rust-guidance 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ea6b7eea6fee` · [字段定义](../../DATASET.md)*
