# quarkiverse/quarkus-chappie

⭐ 16 · JavaScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/quarkiverse/quarkus-chappie) · [官网](https://docs.quarkiverse.io/quarkus-chappie/dev/) · 组织维护

**为 Quarkus 开发模式提供 AI 助手的扩展**

Quarkiverse 下的 Chappie 扩展，为 Quarkus 开发模式（Dev Mode）添加 AI 助手功能，仅作用于开发阶段，不进入生产应用（L29）。通过 Maven 依赖引入项目，可在 Dev UI 中配置 OpenAI 兼容服务或本地 Ollama 作为后端（L31）。1.7.x 起文档检索数据从 Maven Central 自动加载，不再需要预构建 Docker 镜像；旧版本回退到 chappie-ingestion-quarkus 镜像（L33）。Windows 上启用 RAG 需安装 VC++ Redistributable 以支持 ONNX Runtime 嵌入模型，缺失时 RAG 自动禁用（L81-87）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Dev Mode 专用扩展，不影响生产应用（L29）
- 支持 OpenAI 兼容服务或本地 Ollama 作为后端，Dev UI 配置（L31）
- 1.7.x 起文档检索数据从 Maven Central 自动加载（L33）
- Windows RAG 缺 VC++ 运行库时自动降级而非报错（L85-88）

## 适用场景

- 在 Quarkus 开发模式下通过 AI 辅助处理异常等信息
- 用本地 Ollama 或 OpenAI 兼容服务驱动开发助手
- 启用文档检索（RAG）获得带文档上下文的开发辅助

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L7: Chappie powers the Quarkus Dev Assistant. See the Dev Assistant guide for the full documentation.
> L9: This extension adds some AI to your Quarkus dev experience. To use this in your project, simply add the
> L31: To use chappie, you need to configure it with either an OpenAI Compatible Service or have Ollama running locally. Y

## 星数曲线

```mermaid
xychart-beta
    title "quarkiverse/quarkus-chappie 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f7f825809769` · [字段定义](../../DATASET.md)*
