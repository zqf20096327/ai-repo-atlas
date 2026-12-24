# maheshvaikri-code/snapllm

⭐ 44 · C++ · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/maheshvaikri-code/snapllm) · 个人维护

**本地多模型推理引擎：多模型常驻加载与切换，带桌面 UI/CLI/API**

基于 llama.cpp 与 stable-diffusion.cpp 构建的本地推理引擎，可同时加载多个模型并在已常驻模型间切换而无需重新加载权重；提供 OpenAI 兼容 API、React Web UI 与桌面应用，支持文本 LLM、视觉模型与 Stable Diffusion 系列图像生成，采用 vPID 缓存架构（L1/L2）。需从源码编译（Windows/Linux 脚本），也提供 Docker 镜像；README 明确不对延迟作出保证，需用户自行基准测试。面向需要本地运行多模型的开发者。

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

- 多模型常驻管理，模型间切换不重新加载权重
- OpenAI 兼容 API（/v1/chat/completions 等）与 Web UI/桌面应用
- 支持 LLM、VLM 视觉与 Stable Diffusion/SDXL/SD3/FLUX 图像生成
- vPID L2 上下文缓存：预计算 KV cache 与索引查询

## 适用场景

- 在本地同时运行多个 GGUF 模型并按需切换
- 用 OpenAI 兼容端点替换现有 OpenAI API 调用
- 本地图像生成与图像理解（VLM）
- 预计算长文档上下文后按缓存查询回答

## 场景标签

`推理引擎` `图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L35: SnapLLM is a local inference engine built on llama.cpp and
> L70: |**OpenAI-Compatible API**|Drop-in replacement for OpenAI API|
> L73: |**Web UI**|React dashboard served by Vite at `localhost:9780`; the API listens on `localhost:6930`|

## 星数曲线

```mermaid
xychart-beta
    title "maheshvaikri-code/snapllm 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-25 44 → 2026-12-24 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `16f9d1c50c64` · [字段定义](../../DATASET.md)*
