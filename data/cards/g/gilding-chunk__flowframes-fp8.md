# gilding-chunk/flowframes-fp8

⭐ 55 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/gilding-chunk/flowframes-fp8) · [官网](https://lms.transystem.in/portal.php?mod=flowframes-fp8) · 个人维护

**Windows 免安装的本地 AI 生成分发包：解压即运行**

面向 Windows 10/11 x64 用户的预配置便携分发包，捆绑 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，声称无需全局 Python 环境或手动编译 C++ wheel 即可启动。提供浏览器 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点，附带集中存放 checkpoints、LoRA 与 workflow JSON 的便携目录。安装方式为从 Release 页获取安装命令或下载 .zip 解压；README 末尾附大量多语言搜索关键词，内容性质需自行核实。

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

- 预捆绑 CUDA 12.8、Triton、FlashAttention-2，解压后直接启动
- GGUF 与 FP8 低显存量化，面向 8GB–24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- 便携式模型/LoRA/workflow 目录结构

## 适用场景

- 在 Windows 上免配置运行本地图像生成环境
- 低显存 RTX 显卡上使用 GGUF/FP8 量化模型
- 通过本地 OpenAI 兼容 API 端点接入自建工具

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: **Flowframes** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Tr
> L19: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "gilding-chunk/flowframes-fp8 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 44 --> 185
    line [174, 169, 55]
```

2026-12-02 174 → 2026-12-04 55（-119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `e3d20a87f1db` · [字段定义](../../DATASET.md)*
