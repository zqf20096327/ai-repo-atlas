# localhost-pl-ai-lab/bocian

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/localhost-pl-ai-lab/bocian) · [官网](https://localhost.pl) · 组织维护

**波兰语工具调用模型 Bocian 的运行与测试仓库**

本仓库收录 Bocian S 1.0 的运行说明、llama.cpp 补丁与测试脚本，模型权重托管在 Hugging Face。提供两种运行路径：NVFP4 格式权重经 Docker 运行 SGLang 服务（兼容 OpenAI API），GGUF 格式需应用仓库内补丁后的 llama.cpp（补丁添加激活裁剪）。附带 60 条波兰语工具调用基准脚本的运行方式与结果换算脚本。仓库与权重为 Apache-2.0，补丁为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 波兰语工具调用模型，从 Qwen4-35B-A3B 微调
- NVFP4 权重经 SGLang Docker 镜像运行，提供 OpenAI 兼容 API
- GGUF 构建需 llama.cpp 补丁（NVFP4 激活饱和处理）
- 60 条波兰语工具调用基准脚本，代码评估无模型裁判

## 适用场景

- 本地运行波兰语工具调用模型
- 对工具调用能力跑基准测试
- 为 llama.cpp 打 NVFP4 激活补丁

## 场景标签

`模型评测` `推理引擎` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L3: **Bocian S 1.0** to polski model językowy do pracy z narzędziami, dostrojony z Qwen4-35B-A3B.
> L4: W tym repozytorium są instrukcje uruchomienia, poprawka do llama.cpp, skrypty testów i wyniki. Wagi leżą na Hugging 
> L9: |Bocian-35B-A3B-GGUF|GGUF, IQ3_S|llama.cpp z poprawką z tego repozytorium|

## 星数曲线

```mermaid
xychart-beta
    title "localhost-pl-ai-lab/bocian 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-28", "2027-01-01"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-19 4 → 2027-01-01 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `78b76d6f1291` · [字段定义](../../DATASET.md)*
