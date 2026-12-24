# Amet13/paperlock

⭐ 58 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Amet13/paperlock) · [官网](https://amet13.github.io/paperlock/) · 个人维护

**为 LaTeX 论文作者把论文数字与实验结果文件绑定核对的 CLI**

Rust 编写的命令行工具，将论文 .tex 中来自实验的数字（通过 \pl 标记）绑定到 JSON/CSV 结果文件的字段，比对值并报告 stale-number、unknown-key、unverifiable 等规则违例，可执行 fix 自动更正。支持 check 跟踪 \input/\include 引用的文件、图表的 SHA-256 锁定记录、mean±std 多种子统计格式、读取 W&B/MLflow 导出、输出 SARIF 与 JSON，并提供 GitHub Action 用于 CI。纯确定性文本比对，不调用任何模型；数据源限制在项目目录内且不访问网络。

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

- \pl 标记 + paperlock.toml 绑定，check/fix 比对并更正论文数字
- paperlock bind 自动发现结果文件中的匹配数字并生成绑定
- 图表锁定：paperlock lock 记录 SHA-256，防止过期图表发布
- 读取 W&B/MLflow 导出，支持 mean ± std 多种子格式

## 适用场景

- 重跑实验后核对摘要与正文中的指标数字是否过期
- CI 中以 GitHub Action + SARIF 检查论文数字一致性
- rebuttal 阶段用 diff 对比两个版本间数字的变动
- 校验论文图表是否由当前结果文件生成

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: No model decides anything: it compares the text in your paper with the value in your JSON or
> L137: Three tools take a paper from experiment to camera-ready: paperlock (numbers match results),

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/paperlock 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-24"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-13 58 → 2026-12-24 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `72f5a7ef0dcb` · [字段定义](../../DATASET.md)*
