# kafkabronzework/lm-studio-webui-x64

⭐ 186 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/kafkabronzework/lm-studio-webui-x64) · 个人维护

**LM Studio 的 Windows x64 免安装整合包下载与配置门户**

该项目提供 LM Studio v2.1.5 的 Windows 10/11 x64 便携发行：预捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，解压后直接启动，无需全局 Python 环境或手动编译 C++ wheel。启动后提供浏览器交互界面（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型、LoRA 与 workflow JSON 存放于单个便携目录。安装方式为从 Release 页面获取安装命令或下载离线 zip 归档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型与 LoRA 目录组织 checkpoints/LoRAs/workflow
- 针对 8GB–24GB NVIDIA RTX 显存的低显存量化卸载

## 适用场景

- 在 Windows 10/11 上免编译直接运行 LM Studio 本地环境
- 通过浏览器界面与本地 OpenAI 兼容 API 使用本地模型
- 集中管理便携目录下的模型、LoRA 与工作流文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: **LM Studio** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tri
> L20: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "kafkabronzework/lm-studio-webui-x64 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 185 --> 198
    line [197, 186]
```

2026-12-02 197 → 2026-12-03 186（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `9c0992b85d84` · [字段定义](../../DATASET.md)*
