# thinakaranmanokaran/opencode_prompt_enhancer

⭐ 13 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/thinakaranmanokaran/opencode_prompt_enhancer) · [官网](https://thinakaranmanokaran.github.io/opencode_prompt_enhancer/) · 个人维护

**OpenCode 的 /enhance 插件：把草稿改写为更精确的提示词**

面向 OpenCode 终端用户的 TUI 插件，注册 /enhance 命令，将粗糙草稿改写为更清晰、更具体的提示词，并在可滚动模态框中展示结果。依赖已配置的 provider 与模型：有会话时经 session.generate 用会话模型，主界面则创建临时会话后立即删除。支持角色、语气、风格、语言、模板、few-shot 示例等配置项，按默认值/用户配置/项目配置逐字段合并。免费模型共享配额，失败时仅尝试一次不自动切换模型。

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

- /enhance 命令即时改写草稿，模态框支持复制、重试、滚动
- 丰富的提示词配置项：role/experience/tone/style/template/few-shot examples 等
- 默认值→用户配置→项目配置的逐字段合并，null 可清除继承值
- 可显式指定 model 覆盖会话模型，改用无状态生成端点

## 适用场景

- 在 OpenCode 里把随手写的需求草稿改写成结构化提示词
- 按团队约定统一提示词的角色、语气与输出语言
- 用自定义模板和示例固化提示词改写规则

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A TUI plugin for OpenCode that offers `/enhance`. It rewrites a rough draft into a clearer, more specific prompt and
> L13: - A configured provider and model. By default the open session's model is used; from the home screen, the currently

## 星数曲线

```mermaid
xychart-beta
    title "thinakaranmanokaran/opencode_prompt_enhancer 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 14
    line [5, 6, 7, 9, 10, 11, 12, 13, 13]
```

2026-12-12 5 → 2027-01-02 13（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `70112ade80cc` · [字段定义](../../DATASET.md)*
