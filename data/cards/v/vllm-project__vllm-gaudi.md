# vllm-project/vllm-gaudi

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/vllm-project/vllm-gaudi) · 组织维护

**为 vLLM 接入 Intel Gaudi 加速器的硬件插件**

vLLM 项目的 Intel Gaudi 硬件插件，按 vLLM 硬件可插拔 RFC 提供模块化接口，将 Intel Gaudi AI 加速器集成到 vLLM 以运行大语言模型推理。版本与上游 vLLM 版本号同步发布，需配合经过验证的 vLLM 提交哈希使用。安装流程包括准备执行环境、获取已验证 vLLM commit、从源码构建 vLLM、以 pip editable 方式安装插件本体。当前版本仅支持 Intel Gaudi 3，支持 Gaudi 2 的最后版本为 v0.30.0。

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

- 遵循 vLLM Hardware pluggable RFC 的模块化硬件插件接口
- 版本号与上游 vLLM 同步（如 v0.33.0 基于 vLLM 0.33.0）
- 支持 HPU 多卡分布式执行后端并自动覆盖 worker 启动方法为 spawn
- 提供多个 Ubuntu/RHEL 版本的 Dockerfile

## 适用场景

- 在 Intel Gaudi 加速器上运行 vLLM 大模型推理服务
- 需要多卡并行推理时配置 HPU 分布式后端
- 跟进 vLLM 上游 API 变更的 Gaudi 平台适配

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: The vLLM Hardware Plugin for Intel® Gaudi® integrates Intel® Gaudi® AI accelerators with vLLM to optimize large lan
> L32: 2. Get the last verified vLLM commit. While vLLM Hardware Plugin for Intel® Gaudi® follows the latest vLLM commits,

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/vllm-gaudi 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-26", "2026-11-27", "2026-12-06"]
    y-axis "stars" 64 --> 72
    line [65, 67, 69, 68, 70, 71, 71]
```

2026-11-06 65 → 2026-12-06 71（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `17892b7af7de` · [字段定义](../../DATASET.md)*
