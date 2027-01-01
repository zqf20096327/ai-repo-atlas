# polylint/uncomment

⭐ 162 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/polylint/uncomment) · [官网](https://github.com/polylint/uncomment#readme) · 组织维护

**基于 AST 的 300+ 语言注释删除与标签注释检查工具**

uncomment 提供两个功能：基于 tree-sitter AST 的注释删除和标签注释检查。删除时默认保留 TODO/FIXME、文档注释和 lint 指令，且不会误删字符串内的注释样式文本；lint 检查 TODO/FIXME/HACK/XXX 是否携带真实 issue key。支持 306 种语言（55 种内置编译进二进制）、多线程并行、dry-run 预览、按分支变更范围门控提交/PR。提供 CLI、库（Processor API）、GitHub Action、pre-commit hook 及 agent 插件，最初为清理 AI 生成代码中过多注释而建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tree-sitter AST 解析，结构性识别注释，不误伤字符串内容
- 306 种语言支持，55 种内置语法编译进二进制
- 默认保留 TODO/FIXME、文档注释与 lint 指令，~keep 标记可显式保护
- 提供 CLI、库 API、GitHub Action、pre-commit hook 与 agent 插件多种接入方式

## 适用场景

- 清理 AI 生成代码中的解释性注释
- 在 CI 中门控含过期 TODO 的提交/PR
- 批量移除多语言代码库中的注释并保留指令与文档

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L5: uncomment is a comment remover and a comment linter, both built on tree-sitter's AST — so both are
> L43: - **306 languages** — powered by tree-sitter-language-pack, the 55 built-in ones compiled into the binary
> L29: Originally built to clean up AI-generated code drowning in explanatory comments, it now works on

## 星数曲线

```mermaid
xychart-beta
    title "polylint/uncomment 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2027-01-01"]
    y-axis "stars" 144 --> 163
    line [145, 146, 148, 149, 150, 151, 152, 153, 155, 157, 159, 162, 162]
```

2026-12-03 145 → 2027-01-01 162（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `851f53d05ee5` · [字段定义](../../DATASET.md)*
