# proDreams/revu

⭐ 25 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/proDreams/revu) · [官网](https://pressanybutton.ru/) · 个人维护 · 中文 README

**自托管 AI 代码审查服务：自动审查 PR 并发布意见**

ReVu 是部署在自有基础设施上的 Pull Request AI 审查工具，提供两种运行方式：接收 GitHub/Gitea/GitLab/Bitbucket webhook 的常驻服务，以及在 CI 流水线中执行的 `revu review` 命令。审查结果以整体评论或行内评论发布；重复审查会记住先前意见，已修复的问题不重复。支持 flat/deep 两级上下文深度、命名 AI 配置文件、通过单一 YAML 配置，经由 OpenAI 兼容 API 或 GigaChat/YandexGPT 访问 LLM。发布前将评论与 diff 比对校验以防止错误标注。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务器（webhook）与 CI 流水线两种运行方式
- 重复审查记忆先前意见，区分首审与复审的提示词
- deep 模式提供仓库结构、函数体、调用签名与相关测试上下文
- 单实例多 Git 连接，每连接可独立配置 webhook/token/密钥

## 适用场景

- 在同事人工审查前让 AI 先检查 PR、标记潜在问题
- 企业内自托管，代码数据不出内网
- 在 GitHub Actions/GitLab CI 中无需公网地址运行审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L33: ReVu — это AI-ревью для Pull Request: self-hosted вебхук-сервис либо команда в пайплайне.
> L78:  * Совместимость с **OpenAI API** и его альтернативами (OpenRouter, LocalAI, LM Studio и др.), а также

## 星数曲线

```mermaid
xychart-beta
    title "proDreams/revu 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-23 25 → 2026-12-22 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9c99a37ed760` · [字段定义](../../DATASET.md)*
