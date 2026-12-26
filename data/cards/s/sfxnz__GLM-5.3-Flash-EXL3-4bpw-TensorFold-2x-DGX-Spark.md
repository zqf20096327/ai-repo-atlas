# sfxnz/GLM-5.3-Flash-EXL3-4bpw-TensorFold-2x-DGX-Spark

⭐ 10 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/sfxnz/GLM-5.3-Flash-EXL3-4bpw-TensorFold-2x-DGX-Spark) · 个人维护

**在双 DGX Spark 上部署 GLM-5.3-Flash EXL3 4bpw 量化模型的运行配置**

提供在两台 NVIDIA DGX Spark（GB10, sm_121）节点上以 tensor parallel 2 部署 GLM-5.3-Flash EXL3 4bpw 量化权重包的完整方案：含对 TensorFold 运行时的 39 个 Apache-2.0 补丁系列与 Docker 镜像构建流程，默认开启视觉、思考模式、DFlash2 投机解码、分片 FP8 KV、多轮前缀共享等，暴露 /v1/chat/completions 与 /v1/messages 接口，支持 8 路并发流与可选 API key 鉴权。run.sh 自动完成镜像校验分发、权重下载与副本同步。需两台 DGX Spark 硬件；权重包约 175.6 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨两节点 tensor parallel 2 部署，RoCE 直连线运行 NCCL
- 分片 FP8 paged KV 与多轮前缀共享，多会话续轮 1.6–6.1 s 恢复
- run.sh 自动校验镜像哈希、下载权重、同步副本并等待 /health
- 暴露 OpenAI 风格 /v1/chat/completions 与 /v1/messages 接口，支持流式工具调用参数

## 适用场景

- 在两台 DGX Spark 上本地部署 GLM-5.3-Flash 提供推理服务
- 为多个 agent 会话共享大上下文 KV 池
- 复现带证据文件的性能基线数据

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Serve sfxnz/GLM-5.3-Flash-EXL3-4bpw across two NVIDIA DGX Spark (GB10, `sm_121`) nodes at tensor parallel 2 over the
> L10: ./run.sh     # http://<head>:8000/v1, model glm-5.3-flash

## 星数曲线

```mermaid
xychart-beta
    title "sfxnz/GLM-5.3-Flash-EXL3-4bpw-TensorFold-2x-DGX-Spark 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `17ee77c004af` · [字段定义](../../DATASET.md)*
