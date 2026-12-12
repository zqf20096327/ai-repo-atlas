# haifengl/smile

⭐ 6,444 · Java · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/haifengl/smile) · [官网](https://haifengl.github.io) · 组织维护

**面向 JVM 开发者的机器学习与 AI 平台：本地训练与推理**

基于 Java 25 的 JVM 机器学习与 AI 平台，提供 Kotlin/Scala API，覆盖数百种算法：分类、回归、聚类、流形学习、时间序列、NLP、深度学习与视觉。架构含三大组件：可嵌入应用的 Core Engine、基于 Quarkus 的统一推理服务器（经典 ML/ONNX/LLM 三类能力，提供 OpenAI 兼容接口与 Prometheus 指标）、以及含 9 个 AI agent 的本地桌面工作区 Agent Studio。强调自托管运行、进程内 SHAP 可解释性，Maven Central 发布，商业部署需向 HALO.AI 购买许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数百种经典 ML 算法与 LLM 推理（Qwen、DeepSeek、LLaMA-3 等）在同一引擎
- Quarkus 推理服务器：OpenAI 兼容 chat 接口、ONNX Runtime、Prometheus 指标
- 进程内 TreeSHAP/KernelSHAP 可解释性，AutoML 生成可读 notebook
- 支持边缘设备上训练与更新模型（随机森林、GBDT、K-Means 等）

## 适用场景

- 在 JVM 微服务中嵌入分类/回归/聚类模型做实时预测
- 自托管 LLM 推理服务器，数据不出本机网络
- 对高风险决策输出 SHAP 特征归因做审计
- 在边缘网关等资源受限环境训练和更新模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: SMILE (**Statistical Machine Intelligence & Learning Engine**) is a comprehensive,
> L31: - **Comprehensive Breadth in One Engine:** Hundreds of algorithms spanning classification, regression, clustering, 

## 星数曲线

```mermaid
xychart-beta
    title "haifengl/smile 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 6433 --> 6445
    line [6434, 6436, 6438, 6439, 6438, 6437, 6439, 6440, 6439, 6441, 6442, 6444, 6444]
```

2026-11-13 6,434 → 2026-12-12 6,444（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `7892daeb2a09` · [字段定义](../../DATASET.md)*
