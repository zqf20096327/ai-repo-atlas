# CaicoLeung/aic

⭐ 21 · Rust · 推送 2026-12-10 · [GitHub](https://github.com/CaicoLeung/aic) · [官网](https://caicoleung.github.io/aic-web/) · 个人维护 · 中文 README

**把工作区改动拆成原子化提交的 Git CLI 工具，开发者使用**

Rust 编写的命令行工具，读取未暂存的 diff，按 hunk 级别分组并生成符合 Conventional Commits 的原子提交，全程非交互且流式输出模型推理。后端可二选一：LLM API（内置 12 个 provider 配置）或本机已登录的 CLI agent（Claude Code、Codex 等 12 种，headless 单次调用、只读不执行工具）。附带 aic resolve 合并冲突建议、aic undo 一键回退，默认在发送 diff 前拦截疑似密钥内容。MIT 许可，macOS/Linux/Windows 可安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hunk 级拆分：单文件多个不相关改动各自成独立提交
- 无需 API key：复用本机已登录 CLI agent 的认证
- 默认 Redaction Gate：密钥形态内容在发送给 LLM 前拒绝
- aic resolve 按文件提议合并冲突解决方案并完成合并

## 适用场景

- 把混杂多个改动的脏工作区拆成干净的原子提交
- 生成符合 Conventional Commits v1.0.0 规范的提交信息
- 借助 LLM 逐文件审查并解决 git 合并冲突
- 提交前防止密钥误随 diff 发送给模型服务

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: aic turns your messy working tree into a series of clean, atomic commits — powered by the AI you already have.
> L81: Config lives at `~/.config/aic/config.toml` — the single source of truth (env vars are **not** read). Two backends,

## 星数曲线

```mermaid
xychart-beta
    title "CaicoLeung/aic 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-21"]
    y-axis "stars" 20 --> 25
    line [24, 23, 22, 21, 21]
```

2026-11-22 24 → 2026-12-21 21（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a24a4e3407e6` · [字段定义](../../DATASET.md)*
