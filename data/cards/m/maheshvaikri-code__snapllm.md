# maheshvaikri-code/snapllm

⭐ 44 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/maheshvaikri-code/snapllm) · 个人维护

**本地多模型 LLM 推理引擎：多模型常驻免重载切换**

基于 llama.cpp 与 stable-diffusion.cpp 的本地推理引擎，支持同时加载多个模型并在常驻模型间直接选择而无需重载权重（vPID 架构）。提供 OpenAI 兼容 API（默认端口 6930）、React Web UI/桌面应用（端口 9780）、CLI，支持文本 LLM、视觉模型与 Stable Diffusion 图像生成，附带 KV 缓存持久化的 Context API。MIT 许可，需从源码编译或使用 Docker，延迟指标以实际硬件为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型常驻管理，通过 /api/v1/models/switch 免重载切换
- OpenAI 兼容 API，支持文本/视觉/扩散图像生成端点
- GPU/CPU 混合分层与 Apple Silicon Metal 支持
- vPID Context API：预计算 KV 缓存与索引查询

## 适用场景

- 在单机上运行并切换多个 GGUF 模型服务
- 通过 OpenAI 兼容接口接入本地 LLM 到现有应用
- 边缘设备 CPU 环境下运行推理服务
- 本地图像生成与视觉问答混合部署

## 场景标签

`推理引擎` `图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L3:  Local Multi-Model LLM Inference with Desktop UI, CLI & API
> L35: SnapLLM is a local inference engine built on llama.cpp and
> L36: stable-diffusion.cpp. It can keep multiple models loaded and select an

## 星数曲线

```mermaid
xychart-beta
    title "maheshvaikri-code/snapllm 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-27 44 → 2026-12-26 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6138d68f7c8b` · [字段定义](../../DATASET.md)*
