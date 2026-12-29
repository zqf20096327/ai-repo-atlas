# lonecatone23/ComfyUI_LC_Vision_nodes

⭐ 25 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC_Vision_nodes) · 个人维护

**ComfyUI 视觉助手节点包：本地 Qwen-VL 打标/修工作流**

面向 ComfyUI 的自定义节点包，含 9 个节点和 Vision Assistant 侧边栏：修复工作流、定位缺失模型与自定义节点、以引导方式讲解工作流，并提供本地 Qwen3-VL GGUF 节点做图像打标、提示词增强与多图参考。依赖 JamePeng fork 的 llama-cpp-python 视觉版 wheel（PyPI 版无法加载 Qwen3-VL），NVIDIA 环境由 install.py 自动选择匹配 Python×CUDA 组合的 wheel 并校验 sha256；非 NVIDIA GPU 需自行从源码编译（Vulkan/HIP/CPU）。模型常驻内存、自动从 HuggingFace 下载并固定 commit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- install.py 按机器自动匹配 fork wheel 并校验 sha256
- 模型常驻加载，一次调用支持多参考图
- 自动处理上游 fork 的 Fatal Decode Error 状态 bug
- 从 HuggingFace 自动下载 curated 模型并固定 commit 校验

## 适用场景

- 为 ComfyUI 工作流批量生成图像描述/提示词
- 排查 ComfyUI 工作流中缺失的模型与节点
- 在本机离线运行 Qwen3-VL 视觉模型

## 场景标签

`提示工程` `图像生成` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L9: - **Version:** 1.6.58 · **9 nodes** + the **Vision Assistant** sidebar
> L19: LC Vision runs on the **vision build of `llama-cpp-python`** from the JamePeng fork. The one on PyPI can't load Qwe
> L121: - **Model discovery:** scans every path registered under the `LLM` folder key (`models/LLM/GGUF` by default), pair

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC_Vision_nodes 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-26 25 → 2026-12-29 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `82549c6ae248` · [字段定义](../../DATASET.md)*
