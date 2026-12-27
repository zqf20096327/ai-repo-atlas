# maheshvaikri-code/snapllm

⭐ 44 · C++ · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/maheshvaikri-code/snapllm) · 个人维护

**本地多模型 LLM 推理服务：常驻多模型免重载切换**

基于 llama.cpp 与 stable-diffusion.cpp 构建的本地推理引擎，支持同时加载多个 GGUF 模型并在已驻留模型间切换而免重载权重。提供 OpenAI 兼容 API（默认端口 6930）、React Web UI/桌面应用（9780 端口）、Docker 部署与 API Key/CORS/Host 校验等访问控制，支持 Routes 故障转移与连接 vLLM、Ollama 等外部服务。MIT 许可，作者附预印本论文（DOI），提供 Windows/Linux 构建脚本与 macOS 安装包。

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

- 多模型常驻与免重载切换（/api/v1/models/switch）
- OpenAI 兼容 API 与 Web UI/桌面应用
- 支持文本 LLM、视觉模型与 Stable Diffusion 图像生成
- Routes 路由故障转移及连接 vLLM/SGLang/Ollama 等外部服务

## 适用场景

- 在本地机器上同时服务多个 LLM 并按需切换
- 为应用提供 OpenAI 兼容的本地推理端点
- 在无 GPU 的 CPU 环境运行 GGUF 模型
- 通过桌面/Web UI 管理模型加载与 API Key

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L35: SnapLLM is a local inference engine built on llama.cpp and
> L70: |**OpenAI-Compatible API**|Drop-in replacement for OpenAI API|
> L339: Connect vLLM, SGLang, Ollama or another SnapLLM on the **Servers** page. Their models

## 星数曲线

```mermaid
xychart-beta
    title "maheshvaikri-code/snapllm 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-28 44 → 2026-12-27 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d037af2eb286` · [字段定义](../../DATASET.md)*
