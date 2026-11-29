# vllm-project/vllm-gaudi

⭐ 71 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/vllm-project/vllm-gaudi) · 组织维护

**让 vLLM 支持 Intel Gaudi 加速器推理的硬件插件**

按 vLLM 硬件可插拔 RFC 实现的 Intel Gaudi 平台插件，将 Gaudi AI 加速器（HPU）接入 vLLM 以运行大语言模型推理。跟随上游 vLLM 版本发布（如 0.30.0），适配 MoE、MLA、KV cache、量化、serving 等接口变化；平台层在 HPU 上自动将 worker 启动方法覆盖为 spawn。安装需先获取已验证的 vLLM commit 并从源码构建，再以 pip 可编辑方式安装本插件；上游 API 更新可能引入兼容性问题，需使用已验证 commit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 遵循 vLLM Hardware pluggable RFC 的模块化硬件接口
- 跟踪上游 vLLM API 变更（MoE/MLA/KV cache/量化/serving）
- HPU 多卡默认使用 mp 分布式执行后端，平台层自动覆盖 worker 启动方法为 spawn
- 提供 Dockerfile 与多安装方式（含 NIXL）

## 适用场景

- 在 Intel Gaudi 加速器上部署 vLLM 大模型推理服务
- 多卡 HPU 环境下做张量/流水线/数据并行推理
- 需要跟随 vLLM 上游新模型与量化能力时更新插件版本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: vLLM Hardware Plugin for Intel® Gaudi®
> L26: The vLLM Hardware Plugin for Intel® Gaudi® integrates Intel® Gaudi® AI accelerators with vLLM to optimize large lan

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-gaudi 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 64 --> 72
    line [65, 66, 65, 67, 69, 68, 70, 71, 71]
```

2026-10-27 65 → 2026-11-29 71（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8db52bbe3a9c` · [字段定义](../../DATASET.md)*
