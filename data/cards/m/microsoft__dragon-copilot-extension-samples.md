# microsoft/dragon-copilot-extension-samples

⭐ 19 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/microsoft/dragon-copilot-extension-samples) · 组织维护

**为开发者构建 Dragon Copilot 扩展提供示例与 CLI 工具**

微软 Dragon Copilot 产品家族的扩展开发示例仓库，包含共享平台认证文档、Physician Workflow 与 Radiologists Workflow 两类示例工程及最佳实践、OpenAPI/Copilot Studio 会话工具定义（manifest schema 0.4.0-preview.2，Public Preview）、面向 EHR 与企业 API 集成的 Clinical Application Connector 文档，以及一个用于初始化、生成、校验和打包扩展与 Connector 的 CLI 工具（dragon-copilot 命令）。通过 git clone 获取仓库后按产品线阅读对应 QUICKSTART 指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 支持 init/generate/validate/package 三条产品线命令
- 提供 Physician、Radiologists、Connector 三类示例工作流
- Physician 会话工具支持 OpenAPI 与 Copilot Studio 两种形式
- 包含面向 EHR 与企业 API 的集成连接器文档

## 适用场景

- 为 Dragon Copilot 开发自定义临床数据处理扩展
- 将 Dragon Copilot 接入外部临床系统（EHR）
- 开发分析放射报告并返回质量检查建议的扩展

## 场景标签

 · 领域:医疗/扩展开发工具

## 证据(README 行号)

> L3: Welcome! This repository contains sample code, models, OpenAPI specs, and developer tools for building extensions ac
> L53: CLI to easily generate manifests and package integrations for publishing or upload. The CLI supports extensions for

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/dragon-copilot-extension-samples 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-25 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `57bf0af96809` · [字段定义](../../DATASET.md)*
