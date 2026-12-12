# SAP/generative-ai-toolkit-for-sap-hana-cloud

⭐ 31 · Jupyter Notebook · Apache-2.0 · 推送 2026-11-20 · [GitHub](https://github.com/SAP/generative-ai-toolkit-for-sap-hana-cloud) · 组织维护

**SAP HANA Cloud 的 GenAI Python 客户端扩展库**

HANA ML Python 客户端库的扩展，面向 GenAI 场景，提供与 HANA ML、HANA 向量引擎及 SAP GenAI Hub SDK 的集成。包含基于文件的 ContextAgent，支持对话式预测与数据准备流程，内置数据导入、时序画像、预测建模、离群检测、大规模分组预测、模型生命周期管理等技能与工具，并支持 tool calling 与 MCP 传输。提供 Python 执行与 SQL agent 的安全边界说明及向量库配置校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ContextAgent 支持 Markdown 记忆、tool calling 与运行时可选技能
- 内置时序预测、画像、离群检测与大规模分组预测工具集
- python_hanaml_exec 默认禁用，需显式 opt-in 且非沙箱
- SQL agent 需显式 schema/表白名单，默认启用 TLS 与证书校验

## 适用场景

- 在 HANA Cloud 上做时序预测的数据准备与建模流程
- 对话式驱动数据导入、画像与预测结果分析
- 构建受白名单约束的 SQL agent 应用

## 场景标签

`数据分析` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L7: Generative AI Client for SAP HANA Cloud is an extension of the existing HANA ML Python client library, mainly focusi
> L21: The toolkit includes a file-based ContextAgent for conversational forecasting and data-preparation workflows with M

## 星数曲线

```mermaid
xychart-beta
    title "SAP/generative-ai-toolkit-for-sap-hana-cloud 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-13 31 → 2026-12-12 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `519decf7a10d` · [字段定义](../../DATASET.md)*
