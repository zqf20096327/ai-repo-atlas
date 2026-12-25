# polylint/uncomment

⭐ 159 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/polylint/uncomment) · [官网](https://github.com/polylint/uncomment#readme) · 组织维护

**给开发者的 AST 级注释删除与标签注释检查工具**

基于 tree-sitter 语法树的注释移除器与标签注释检查器：按语法结构识别注释节点，不会误删字符串内的注释样式文本；默认保留 TODO/FIXME、文档注释和 lint 指令，`uncomment lint` 检查 TODO/FIXME/HACK/XXX 是否带真实 issue key。支持整树、分支变更或指定行范围，可门禁提交与 PR，含并行处理与 dry-run 模式。覆盖 tree-sitter-language-pack 的 306 种语言，语法内置于二进制。以 CLI、库（Rust）、GitHub Action、pre-commit hook 与 agent 插件形式分发。最初为清理 AI 生成代码中的说明性注释而建。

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

- 基于 tree-sitter AST 结构识别注释，声明不误伤字符串内容
- 支持 tree-sitter-language-pack 的 306 种语言，语法编译进二进制
- 保留规则可配置：TODO/FIXME、文档注释、~keep 标记、各语言 lint 指令
- 提供 Homebrew/Scoop/Cargo/npm/pip 多渠道安装及 dry-run 预览

## 适用场景

- 清理 AI 生成代码中的冗余说明性注释
- 在 CI 中门禁检查 TODO/FIXME 是否关联真实 issue
- pre-commit 阶段对暂存文件做注释策略检查
- 以库形式在已有 tree-sitter 解析流程中复用其 Processor API

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L5: uncomment is a comment remover and a comment linter, both built on tree-sitter's AST — so both are
> L29: Originally built to clean up AI-generated code drowning in explanatory comments, it now works on
> L153: uncomment ships with 55 built-in language configurations and can process any of the **306 languages**

## 星数曲线

```mermaid
xychart-beta
    title "polylint/uncomment 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 143 --> 160
    line [144, 145, 146, 148, 149, 150, 151, 152, 153, 155, 157, 159, 159]
```

2026-11-26 144 → 2026-12-25 159（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `37ddcf48651a` · [字段定义](../../DATASET.md)*
