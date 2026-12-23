# saphan-ai/proven

⭐ 19 · Go · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/saphan-ai/proven) · [官网](https://saphan.ai) · 个人维护

**可无模型运行的代码审查工具：只报告可证明的缺陷与风险**

Proven 审查 Git 变更与 pull request：对照 OSV/CISA KEV/EPSS 等公开数据源检查依赖风险，运行确定性规则，标记缺失或占位性的提交描述，生成 JSON/SARIF/Markdown/HTML 报告。无模型模式下不调用任何模型 API；接入 OpenAI 兼容 API 或已认证的 CLI 账号后，可追加代码调查、生成回归测试并对比声明范围与实现。当前支持 Go（含注释检查）的测试生成与修复验证，Python/TypeScript/JavaScript 支持部分能力，README 标注为开发预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无模型模式：零模型调用完成依赖风险检查与规则审查
- 接入 OpenAI 兼容 API 后追加代码调查、回归测试生成与声明范围比对
- PR 描述、提交消息、评论逐条独立评估并保留原始引用
- 适配器架构：语言、数据源、模型、测试运行器均可扩展

## 适用场景

- 在接入模型账号前对依赖变更做无模型的依赖风险审查
- 核验 PR 描述与提交消息所声明范围是否与代码一致
- 在 CI 中输出含证据引用的 JSON/SARIF 审查报告

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Proven reviews Git changes and pull requests. It checks dependency risks against public data, runs deterministic rul
> L15: No model account, model API key or vendor CLI is needed for the standalone image.
> L144: Use an OpenAI-compatible API, or an authenticated CLI account you already have. Vendor CLIs and login profiles are

## 星数曲线

```mermaid
xychart-beta
    title "saphan-ai/proven 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-23"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-24 17 → 2026-12-23 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `4ce52ebb2ef4` · [字段定义](../../DATASET.md)*
