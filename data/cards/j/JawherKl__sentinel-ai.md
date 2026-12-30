# JawherKl/sentinel-ai

⭐ 31 · Go · 推送 2026-12-05 · [GitHub](https://github.com/JawherKl/sentinel-ai) · [官网](https://sentinel-ai-nine.vercel.app) · 个人维护

**给开发者的 AI 安全扫描与代码助手（Go 后端 API）**

用 Go + Gin 构建的 AI 代码安全助手后端：通过 HTTP API 提供实时安全扫描（基于 AST 解析加 regex 规则，检测 Mass Assignment、SQL 注入、XSS、硬编码密钥等）、代码重构建议、文档生成与带会话记忆的交互式聊天。AI 能力通过 OpenRouter API 接入多个模型（deepseek/grok/qwen/glm），附带解释缓存、速率限制与重试逻辑。README 描述的 VSCode 扩展与 CLI 工具仍在 Roadmap 未完成阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 AST 解析加 regex 规则的漏洞检测（SQL 注入/XSS/硬编码密钥等）
- 通过 OpenRouter 接入 DeepSeek、Grok、Qwen、GLM 多模型
- 提供 /analyze、/refactor、/document、/chat 等 HTTP API 端点
- 解释缓存（TTL 可配）与自适应速率限制

## 适用场景

- 编写 Go 代码时即时检测安全漏洞并获取解释
- 通过 API 生成代码重构建议与文档
- 与 AI 进行带上下文记忆的编程对话

## 场景标签

`代码审查` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L16: **Sentinel AI** is a cutting-edge development tool that integrates AI-powered security scanning directly into your 
> L41: - **AI Integration**: OpenRouter API with multi-model support

## 星数曲线

```mermaid
xychart-beta
    title "JawherKl/sentinel-ai 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-12", "2026-12-18", "2026-12-28", "2026-12-30"]
    y-axis "stars" 13 --> 32
    line [14, 18, 20, 31, 31]
```

2026-12-06 14 → 2026-12-30 31（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bbfb2f8316f0` · [字段定义](../../DATASET.md)*
