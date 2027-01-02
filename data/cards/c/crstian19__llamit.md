# crstian19/llamit

⭐ 13 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/crstian19/llamit) · [官网](https://llamit.crstian.me) · 个人维护

**VS Code 扩展：用本地 Ollama 生成语义化 commit 消息**

VS Code 扩展 + Go CLI 后端组成的提交消息生成工具：在源代码管理面板读取 Git diff，按 Conventional、Angular、Gitmoji、Karma、Semantic、Google 或自定义格式构建提示，调用本地 Ollama 或任意 OpenAI 兼容的 /v1/chat/completions 端点，将生成的消息写入 SCM 输入框。Go CLI 带重试逻辑与 stdout/stderr 分离；2.0.0 起支持任意端点并迁移旧的 ollamaUrl 设置。需 VS Code 1.85+ 与一个可用的模型端点；项目处于维护模式，仅做安全修复与依赖更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Ollama 与任意 OpenAI 兼容聊天补全端点
- 7 种提交消息格式加自定义提示模板
- Go CLI 后端：重试逻辑、stdout/stderr 分离
- 仅安装/更新时发送匿名遥测，可一键关闭

## 适用场景

- 在 VS Code 里一键为暂存改动生成规范提交消息
- 本地 Ollama 模型离线生成提交信息
- 团队统一 Conventional Commits 等提交格式

## 场景标签

 · 领域:开发者工具/IDE 插件

## 证据(README 行号)

> L13: **Generate semantic commit messages using Ollama or any OpenAI-compatible endpoint.**
> L22: - Generate commit messages directly from VS Code Source Control

## 星数曲线

```mermaid
xychart-beta
    title "crstian19/llamit 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `743f402a7500` · [字段定义](../../DATASET.md)*
