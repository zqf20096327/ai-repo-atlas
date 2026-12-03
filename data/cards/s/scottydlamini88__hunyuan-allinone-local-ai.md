# scottydlamini88/hunyuan-allinone-local-ai

⭐ 183 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/scottydlamini88/hunyuan-allinone-local-ai) · 个人维护

**Windows 便携一体化本地 AI 运行环境，免配置直接启动**

面向 Windows 10/11 x64 的预配置自包含发行包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声明无需全局 Python 环境或手动 C++ 编译即可启动。提供一键启动的本地 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，并按 8–24GB 显存的 NVIDIA RTX GPU 做显存卸载配置。安装方式为门户页面给出的安装命令或下载离线 zip 解压，配置存于 config/settings.json。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自包含发行包：捆绑 CUDA 12.8、Triton、FlashAttention-2 运行时
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- GGUF/FP8 低显存量化，针对 8/12/16/24GB NVIDIA RTX GPU
- 便携式模型与 LoRA 目录组织 checkpoints、LoRA 与 workflow JSON

## 适用场景

- 在 Windows 上免配置直接运行本地 AI 工作流
- 低显存 RTX 显卡上以量化方式运行模型
- 需要本地 OpenAI 兼容 API 端点接入其他工具

## 场景标签

`图像生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L13: **Hunyuan AllInOne** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "scottydlamini88/hunyuan-allinone-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 182 --> 191
    line [190, 183]
```

2026-12-02 190 → 2026-12-03 183（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `9625560a34a9` · [字段定义](../../DATASET.md)*
