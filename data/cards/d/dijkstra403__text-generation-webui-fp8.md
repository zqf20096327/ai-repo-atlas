# dijkstra403/text-generation-webui-fp8

⭐ 96 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/dijkstra403/text-generation-webui-fp8) · [官网](https://lms.transystem.in/portal.php?mod=text-generation-webui-fp8) · 个人维护

**Windows 免编译本地 LLM 文本生成 WebUI 便携发行版**

面向 Windows 10/11 x64 用户的 Text Generation WebUI 预配置独立发行版，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，启动时无需配置全局 Python 环境或手动编译 C++ wheel。提供浏览器界面（127.0.0.1:7860）与 OpenAI 兼容 API 端点，模型检查点、LoRA 与工作流 JSON 存放于单一便携目录。安装走 Release 页面的安装命令或离线 .zip 解压；内存要求 4 GB 起、推荐 8 GB 以上。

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

- 捆绑 CUDA 12.8、Triton 与 FlashAttention-2/SageAttention 注意力内核
- GGUF 与 FP8 低显存量化，支持 8–24 GB NVIDIA RTX GPU 显存卸载
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 模型、LoRA 与工作流 JSON 集中于单一便携目录

## 适用场景

- 在 Windows 上免编译运行本地文本生成模型
- 通过浏览器界面交互并调用 OpenAI 兼容 API
- 低显存显卡上以 GGUF/FP8 量化方式加载模型

## 场景标签

 · 领域:LLM 推理/本地部署

## 证据(README 行号)

> L13: **Text Generation WebUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CU
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "dijkstra403/text-generation-webui-fp8 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 82 --> 257
    line [243, 234, 96]
```

2026-12-02 243 → 2026-12-04 96（-147）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `ceccc786d0d9` · [字段定义](../../DATASET.md)*
