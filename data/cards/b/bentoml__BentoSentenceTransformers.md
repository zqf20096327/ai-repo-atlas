# bentoml/BentoSentenceTransformers

⭐ 15 · Python · 推送 2026-12-10 · [GitHub](https://github.com/bentoml/BentoSentenceTransformers) · 组织维护

**用 BentoML 构建 SentenceTransformers 文本嵌入推理 API 的示例项目**

BentoML 官方示例项目，演示如何将 SentenceTransformers 模型 all-MiniLM-L6-v2 部署为句子/文本嵌入推理 API 服务器。通过 git clone 获取源码并安装 requirements.txt 依赖，以 bentoml serve 启动 HTTP 服务，提供 /encode 端点，支持 CURL、Python 客户端（SyncHTTPClient）与 Swagger UI 调用，并带 Prometheus 指标端点；可用 BentoML 生成 OCI 兼容镜像自行部署到自有基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 all-MiniLM-L6-v2 模型封装为 HTTP 嵌入推理服务（/encode 端点）
- 提供 CURL 与 Python SyncHTTPClient 两种调用示例
- 服务自带 Prometheus 指标端点
- 支持用 BentoML 生成 OCI 兼容镜像进行自定义部署

## 适用场景

- 为应用搭建句子/文本嵌入 API 服务
- 参考 BentoML 模型服务化的工程写法
- 在自有基础设施上以 OCI 镜像部署嵌入服务

## 场景标签

`语义搜索` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L5: This is a BentoML example project, demonstrating how to build a sentence embedding inference API server, using a Sen
> L19: We have defined a BentoML Service in `service.py`. Run `bentoml serve` in your project directory to start the Servi
> L49: For custom deployment in your own infrastructure, use BentoML to generate an OCI-compliant image.

## 星数曲线

```mermaid
xychart-beta
    title "bentoml/BentoSentenceTransformers 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `05e40b1102ae` · [字段定义](../../DATASET.md)*
