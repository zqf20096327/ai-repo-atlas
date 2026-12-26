# rwjxrj/opencode-prompt-optimization

⭐ 3 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/rwjxrj/opencode-prompt-optimization) · [官网](https://github.com/rwjxrj/opencode-prompt-optimization) · 个人维护 · 中文 README

**OpenCode Desktop 内一键将草稿优化为结构化 prompt 的插件**

面向 OpenCode Desktop 的轻量 GUI 插件：在输入框工具栏加入展开按钮，读取用户草稿，调用用户已接入的模型将其结构化为目标、范围、约束、交付物与验收标准，并原地写回。支持三档扩展模式、保留 @file 引用为真实 chips、内存中保留最多 5 个版本可撤销/重生成、可选读取 package.json 与规则文件注入项目上下文。要求 OpenCode Desktop 2.2.5 与用户自有模型（BYOK），状态标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一键将模糊草稿扩展为含目标/范围/需求/交付物/验收的结构化 prompt
- @file 引用与 /command 令牌掩码后原样恢复，保持可点击 chips
- 最多 5 个生成版本留内存，支持 Undo/Regenerate
- 提供英文与简体中文双语界面，输出语言可固定或跟随输入

## 适用场景

- 在 OpenCode Desktop 里把一句话草稿快速补全为可审查的结构化 prompt
- 多人协作前统一 prompt 的范围与验收标准写法
- 按项目规则文件注入上下文生成更贴合仓库的 prompt

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L23: **opencode-prompt-optimization** is a lightweight OpenCode Desktop GUI plugin. It adds an expand button to the comp
> L25: - **Designed for:** OpenCode Desktop users who write natural-language prompts and want a structured first draft wit

## 星数曲线

```mermaid
xychart-beta
    title "rwjxrj/opencode-prompt-optimization 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `900156059393` · [字段定义](../../DATASET.md)*
