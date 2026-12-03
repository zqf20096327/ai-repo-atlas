# shepherdcypress/langflow-local-ai

⭐ 152 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/shepherdcypress/langflow-local-ai) · 个人维护

**为 Windows 用户提供 Langflow 的免安装本地运行包**

自称 Langflow v2.7.7 的 Windows 10/11 x64 便携版分发：预打包 CUDA 12.8、Triton、FlashAttention-2 及 GGUF/FP8 量化运行时，免全局 Python 环境与手动编译。提供浏览器可视化 Studio（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型与 LoRA 文件集中管理于便携目录。通过 Release 页面获取安装命令或 .zip 离线包，配置位于 config/settings.json。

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

- 预打包 CUDA 12.8/Triton/FlashAttention-2，免环境配置直接启动
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 针对 8–24GB 显存 NVIDIA RTX GPU 的 GGUF/FP8 量化内存调度
- 便携式模型/LoRA/工作流目录结构

## 适用场景

- 在 Windows 上免配置运行 Langflow 可视化流程
- 在消费级 RTX 显卡上以量化方式本地运行模型
- 搭建本地 OpenAI 兼容 API 供其他程序调用

## 场景标签

`工作流自动化` `推理引擎` `模型量化` · 领域:效率与自动化

## 证据(README 行号)

> L13: **Langflow** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Trit
> L18: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "shepherdcypress/langflow-local-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-03"]
    y-axis "stars" 151 --> 162
    line [161, 152]
```

2026-12-02 161 → 2026-12-03 152（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `937059688ce5` · [字段定义](../../DATASET.md)*
