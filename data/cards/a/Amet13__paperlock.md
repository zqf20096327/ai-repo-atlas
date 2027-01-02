# Amet13/paperlock

⭐ 58 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Amet13/paperlock) · [官网](https://amet13.github.io/paperlock/) · 个人维护

**科研论文数字一致性校验 CLI：锁定正文数值与实验结果一致**

Rust 编写的命令行工具，用于科研论文可复现性：将 LaTeX 论文中 `\pl{} 标记的数字绑定到 JSON/CSV 结果文件的路径，`check` 逐条比对并输出 stale-number 等规则结果（含文件与行号），`fix` 可自动更新。`bind` 自动发现可绑定的数字，`lock` 用 SHA-256 记录图表来源以检测过期图片，`import` 读取 Weights & Biases / MLflow 导出。支持 SARIF、JSON 输出与 GitHub Action，明确声明无模型参与判断。提供安装脚本、cargo 源码构建与 CI Action。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- \pl{} 标记将论文数字绑定到 JSON/CSV 结果文件并逐一校验
- figure lock 用 SHA-256 记录图表来源，检测数据变更后的过期图
- paperlock bind 自动发现并写入绑定项，ambiguous 数字保留不动
- 输出 SARIF/JSON，可集成 GitHub Action 与代码扫描

## 适用场景

- 实验重跑后检查论文摘要与表格里的数字是否过期
- 投稿前批量修复 LaTeX 中与结果文件不一致的数值
- CI 中校验论文数字与图表，防止陈旧结果进入稿件
- rebuttal 阶段对比不同版本论文中变动的数字

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L12: 91.2. paperlock finds every number in your `.tex` that no longer matches your results files,
> L15: No model decides anything: it compares the text in your paper with the value in your JSON or

## 星数曲线

```mermaid
xychart-beta
    title "Amet13/paperlock 星数(近 2 点)"
    x-axis ["2026-12-13", "2027-01-02"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-13 58 → 2027-01-02 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1220b2fcf9b8` · [字段定义](../../DATASET.md)*
