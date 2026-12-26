# maheshvaikri-code/snapllm

⭐ 44 · C++ · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/maheshvaikri-code/snapllm) · 个人维护

**本地多模型 LLM 推理引擎，常驻模型免重载切换**

基于 llama.cpp 与 stable-diffusion.cpp 构建的本地推理引擎，可同时加载多个模型并在已驻留模型间选择而无需重载权重。提供 OpenAI 兼容 API（端口 6930）、React Web UI/桌面应用（端口 9780）、CLI，支持文本 LLM、视觉模型与 Stable Diffusion 图像生成，含 KV cache 持久化的 vPID Context API。从源码构建，也提供 Docker 镜像与 macOS Releases 下载；非回环绑定需设置 API key，README 明确不做延迟保证。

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

- 多模型常驻与切换选择，无需重载权重
- OpenAI 兼容 API 与 React Web UI/桌面应用
- 支持 LLM、视觉（VLM）与 Stable Diffusion 多模态
- vPID Context API 持久化 KV cache 到磁盘

## 适用场景

- 在一台机器上同时服务多个 GGUF 模型并快速切换
- 本地替代 OpenAI API 端点供应用调用
- 本地方析图像与生成图像（VLM/SD）
- 文档预计算 KV cache 后离线问答

## 场景标签

`推理引擎` `图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L35: SnapLLM is a local inference engine built on llama.cpp and
> L66: |**Resident Model Selection**|Select between loaded models without reloading their weights|
> L70: |**OpenAI-Compatible API**|Drop-in replacement for OpenAI API|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cc4ace798f8c` · [字段定义](../../DATASET.md)*
