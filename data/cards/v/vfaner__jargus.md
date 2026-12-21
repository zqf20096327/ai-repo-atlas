# vfaner/jargus

⭐ 33 · Java · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/vfaner/jargus) · [官网](https://jargus.qqmu.com/) · 个人维护 · 中文 README

**给 Java 团队的单 JAR 代码评审平台，静态分析加可选 AI 评审**

基于 Spring Boot 的 Java 代码质量评审平台，以单个 JAR 或 Docker 镜像交付，内嵌 H2 数据库，完全离线可用。提供 19 个本地静态检查器（缺陷、安全、架构、并发、冗余、依赖 CVE），五级评分与质量门禁，Webhook 触发 CI 扫描并回写 commit status 与 MR/PR 评论，HTML/PDF 中文报告邮件推送。AI 深度评审为可选功能，通过 OpenAI 兼容 / Anthropic 双协议接入 12 个厂商模板，对单条问题生成分析、修复方案与修复代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个本地静态分析检查器，覆盖缺陷、安全、架构、并发、冗余与依赖 CVE 六大质量域
- 五级评分与质量门禁，扣分与阈值页面自定义即时生效
- Webhook 触发扫描，自动回写 commit status 与 MR/PR 评论并阻断不达标合并
- 可选 AI 深度评审：OpenAI 兼容 / Anthropic 双协议，内置 12 个厂商模板，API Key AES 加密

## 适用场景

- 中小 Java 团队在不引入独立服务器与数据库的情况下搭建代码质量平台
- CI/CD 流水线按门禁结论自动阻断不达标合并
- 内网隔离或信创环境中运行离线代码评审
- 接入国产大模型对扫描问题生成修复建议

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: > 开箱即用的 Java 代码质量评审平台：本地静态分析引擎 + 可选 AI 深度评审 + SonarQube 式五级评分与质量门禁 + CI/CD 全链路联动 + 扫描报告邮件推送。
> L33: - **AI 深度评审（可选）**：OpenAI 兼容 / Anthropic 双协议，内置 12 个厂商模板（百炼 / 方舟 / DeepSeek / Kimi / 智谱 / 千帆 / Gemini / Claude / Oll

## 星数曲线

```mermaid
xychart-beta
    title "vfaner/jargus 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 34, 33, 33]
```

2026-11-22 33 → 2026-12-21 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b55e187dd144` · [字段定义](../../DATASET.md)*
