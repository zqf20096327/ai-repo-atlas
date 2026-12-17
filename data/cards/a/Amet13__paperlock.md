# Amet13/paperlock

⭐ 58 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Amet13/paperlock) · [官网](https://amet13.github.io/paperlock/) · 个人维护

**让 LaTeX 论文中的数字与实验结果文件保持一致的 CLI**

Rust 编写的命令行工具，属于 paper pipeline（paperlock → overfull → proofback → shipout）的一环。用法：在 LaTeX 中用 \pl 宏包裹来自实验的数字，在 paperlock.toml 中声明每个 key 对应的 JSON/CSV 结果文件与路径，check 命令逐条比对并输出 stale-number/unknown-key/unverifiable 三类发现及文件行号，fix 可自动更新不一致的数字。明确声明不做任何模型判断，只做文本与结果值的比对；读不到结果时标记 unverifiable。限制：结果文件须位于项目目录内、不超过 64 MB、不访问网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- \pl 宏 + paperlock.toml 绑定数字与 JSON/CSV 结果路径
- check 输出 stale-number / unknown-key / unverifiable 三类规则与行号，支持 --json 机器可读输出
- fix 自动更新不一致数字，保留手工书写的 \% 等格式
- 安全限制：结果文件仅限项目目录、64 MB 上限、不联网

## 适用场景

- 重跑实验后检查摘要与正文中的指标数字是否过期
- 论文投稿前批量校正与结果文件不一致的数值
- 为论文仓库接入 CI 做可复现性检查（--json 输出便于集成）

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: No model decides anything: it compares the text in your paper with the value in your JSON or
> L13: CSV file. When it cannot read the result, it says "unverifiable" and why; it never says "fine".
> L66: Sources must sit inside the project folder (no absolute paths, no `..`), are limited to 64 MB,

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/paperlock 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-13 58 → 2026-12-17 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `72585884dae6` · [字段定义](../../DATASET.md)*
