# virolea/lintus

⭐ 13 · Rust · MIT · 推送 2026-11-16 · [GitHub](https://github.com/virolea/lintus) · 个人维护

**给开发者的自然语言规则代码检查器：用 LLM 判定违规**

用 Rust 编写的命令行 linter：规则以 YAML 中的自然语言问题定义，对每个匹配文件将问题发给 Jev 模型，得到带概率的 true/false 判定（noul），据此报告违规。支持全树扫描、--diff/--staged 增量检查、--locate 定位引发违规的行，输出 text/github/json 格式，可退出码控制。提供安装脚本、cargo 安装、GitHub Action 与 pre-commit hook；运行需 Jev API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则以 YAML 自然语言问题编写，含 criteria/threshold/offense_when 属性
- --locate 按 base+hunk+行逐级请求定位违规行（50 hunk/20 行上限）
- GitHub Actions 注解与 PR review 评论输出、pre-commit hook 集成
- 限流与过载响应指数退避重试，每次每文件三次

## 适用场景

- 为仓库编写传统 linter 无法表达的自定义规则
- 在 CI 中对 PR 变更文件做自然语言规则检查并生成注解
- pre-commit 检查暂存文件内容

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A linter whose rules are written in plain language.
> L6: about a file. For every file a rule applies to, Lintus asks the question to the
> L7: Jev model as a *noul* (a true/false judgement with a

## 星数曲线

```mermaid
xychart-beta
    title "virolea/lintus 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `23602839a267` · [字段定义](../../DATASET.md)*
