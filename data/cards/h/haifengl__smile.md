# haifengl/smile

⭐ 6,448 · Java · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/haifengl/smile) · [官网](https://haifengl.github.io) · 组织维护

**JVM 上的机器学习与 AI 平台：训练、推理与 Agent 工作区**

面向 JVM 的机器学习平台，基于 Java 25 构建，提供 Kotlin/Scala API。覆盖分类、回归、聚类、流形学习、时间序列、NLP、深度学习、计算机视觉等数百种算法，并提供 LLM 本地推理（Qwen、DeepSeek、LLaMA 等，OpenAI 兼容 REST 接口）。由三部分组成：可嵌入应用的 core 引擎、基于 Quarkus 的 SMILE Serve 推理服务器、含 10 个 Agent 的桌面工作区 Studio。开源项目与学术研究免费，商业部署需向 HALO.AI 获取商业许可。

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

- 数百种经典 ML 算法与 PyTorch 风格的 Java 深度学习模块
- SMILE Serve 统一推理服务器：经典 ML、ONNX、LLM Chat 同进程服务
- TreeSHAP 与 KernelSHAP 的进程内特征归因解释
- 支持本地 LLM 推理：KV cache、推测解码、量化、张量/专家并行

## 适用场景

- 在 JVM 微服务或边缘设备上嵌入模型训练与推理
- 自托管 OpenAI 兼容的 LLM 推理服务
- 对高风险决策模型做 SHAP 特征归因审计
- 用 Agent Studio 搭建多 Agent 桌面工作区

## 场景标签

`多智能体` `模型训练` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L6: SMILE (**Statistical Machine Intelligence & Learning Engine**) is a comprehensive,
> L31: - **Comprehensive Breadth in One Engine:** Hundreds of algorithms spanning classification, regression, clustering, 
> L41: #### 2. SMILE Serve: Unified Inference Runtime

## 星数曲线

```mermaid
xychart-beta
    title "haifengl/smile 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6438 --> 6449
    line [6439, 6441, 6442, 6444, 6445, 6446, 6447, 6448, 6447, 6448, 6448]
```

2026-12-04 6,439 → 2027-01-02 6,448（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a3496c179abd` · [字段定义](../../DATASET.md)*
