# sophiaharden384/smooth-workflow-local-ai

⭐ 200 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/sophiaharden384/smooth-workflow-local-ai) · 个人维护 · 中文 README

**Windows 本地 CUDA/GGUF 推理运行器与便携 WebUI 分发包**

面向 Windows 10/11 x64 用户的预配置便携分发：内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，启动本地 WebUI（127.0.0.1:7860）和 OpenAI 兼容 API 端点，管理 checkpoints、LoRA 与 workflow JSON 目录。安装方式为门户页 setup 命令或下载 zip 解压，通过 config/settings.json 配置。注意：README 以 SEO 关键词堆砌为主（L65-67 多语言下载搜索词），技术细节较少，来源可信度有限。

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

- 预打包 CUDA 12.8、Triton、FlashAttention-2、GGUF/FP8 运行时
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 针对 8-24GB NVIDIA RTX 显存的低显存量化卸载
- 便携式模型与 LoRA 目录组织

## 适用场景

- 在 Windows 上免配置运行本地推理工作流
- 低显存 RTX 显卡上运行 GGUF/FP8 量化模型
- 通过 OpenAI 兼容 API 在本地接入应用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Smooth Workflow** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-
> L65: ## Search Tags & Related Queries

## 星数曲线

```mermaid
xychart-beta
    title "sophiaharden384/smooth-workflow-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 199 --> 207
    line [206, 200]
```

2026-12-02 206 → 2026-12-03 200（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 low · 依据 README sha `04b158df62c3` · [字段定义](../../DATASET.md)*
