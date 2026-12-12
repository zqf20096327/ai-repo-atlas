# whoamins/ai-inf-scan

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/whoamins/ai-inf-scan) · 个人维护

**扫描自有网络中 AI 服务并盘点模型、向量库、笔记本的清单工具**

面向自有 AI 基础设施的去重清单式扫描器：扫描指定网段或端口，按服务应答识别 Ollama、vLLM、MLflow、Jupyter 等服务，列出模型、嵌入模型、向量集合、实验、notebook 与工件，可输出 JSON 与 CycloneDX AI-BOM。支持与历史基线对比做变更监控（新增/移除/暴露事件），读取凭据仅来自环境变量。工具只读、不运行推理、不猜测密码；识别结果附 confidence 与 coverage 字段，标注识别可靠性与读取完整度。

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

- 识别约 30 种 AI 服务及其模型、向量集合、实验、notebook 等资源
- 支持基线对比监控，输出 service_changed/resource_added 等变更事件
- 可导出 CycloneDX 1.6 AI-BOM，供 Dependency-Track 等工具读取
- 仅读取式探测：不运行推理、不绕过认证，凭据只从环境变量取

## 适用场景

- 盘点公司内网部署了哪些 AI 服务和模型
- 定期扫描并对比基线，发现新增服务或暴露面变化
- 为内部 AI 资产生成 CycloneDX AI-BOM 清单

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: An inventory of _your own_ AI infrastructure. The tool finds services, identifies them by what they answer, and list
> L56: |Ollama, LM Studio, vLLM, SGLang, llama.cpp, LiteLLM, TGI, Xinference, LocalAI, any OpenAI-compatible API|models, t

## 星数曲线

```mermaid
xychart-beta
    title "whoamins/ai-inf-scan 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-07 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `076599353de9` · [字段定义](../../DATASET.md)*
