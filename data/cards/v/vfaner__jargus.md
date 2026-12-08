# vfaner/jargus

⭐ 34 · Java · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/vfaner/jargus) · [官网](https://jargus.qqmu.com/) · 个人维护 · 中文 README

**中小 Java 团队的开箱即用代码评审平台，可选 AI 深度评审**

以单个 JAR 或单个 Docker 镜像交付的 Java 代码评审平台，内置 H2 数据库零外部依赖、完全离线可用。本地静态分析引擎含 19 个检查器，覆盖缺陷、安全、架构分层、并发、重复代码与依赖 CVE 六大质量域；提供五级评分与质量门禁、CI/CD Webhook 联动、HTML/PDF 中文报告与邮件推送。AI 深度评审为可选功能，经 OpenAI 兼容/Anthropic 双协议接入大模型，生成单条问题的修复建议。界面、规则、报告原生中文。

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

- 19 个静态检查器，覆盖缺陷/安全/架构/并发/重复代码/依赖 CVE
- 可选 AI 深度评审：OpenAI 兼容与 Anthropic 双协议，内置 12 个厂商模板
- 五级评分与质量门禁，Webhook 触发并回写 commit status 与 MR/PR 评论
- 单 JAR/单 Docker 镜像交付，内嵌 H2，支持达梦/金仓/openGauss 等信创数据库

## 适用场景

- 中小 Java 团队内网隔离环境下的代码质量扫描与门禁
- CI 流水线中按门禁结论自动阻断合并并回评 MR/PR
- 为国产化项目选配达梦/金仓等数据库驱动的评审平台
- 接入国产大模型对扫描问题生成修复建议

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: > 开箱即用的 Java 代码质量评审平台：本地静态分析引擎 + 可选 AI 深度评审 + SonarQube 式五级评分与质量门禁 + CI/CD 全链路联动 + 扫描报告邮件推送。
> L32: - **本地静态分析**：完全离线，19 个检查器覆盖六大质量域——缺陷（空指针 / 资源泄露 / 异常处理）、安全（SQL 注入 / 命令注入 / 反序列化 / 硬编码密钥 / XXE / SSRF 等）、架构分层、并发、风格冗
> L33: - **AI 深度评审（可选）**：OpenAI 兼容 / Anthropic 双协议，内置 12 个厂商模板（百炼 / 方舟 / DeepSeek / Kimi / 智谱 / 千帆 / Gemini / Claude / Oll

## 星数曲线

```mermaid
xychart-beta
    title "vfaner/jargus 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-12-05", "2026-12-08"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-08 33 → 2026-12-08 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d0065950817d` · [字段定义](../../DATASET.md)*
