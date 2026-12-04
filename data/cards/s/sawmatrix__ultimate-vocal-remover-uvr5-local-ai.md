# sawmatrix/ultimate-vocal-remover-uvr5-local-ai

⭐ 68 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/sawmatrix/ultimate-vocal-remover-uvr5-local-ai) · [官网](https://rateclue.com/installer.php?ver=ultimate-vocal-remover-uvr5-local-ai) · 个人维护

**给 Windows 用户提供人声分离工具 UVR5 的本地便携整合包**

UVR5 v2.8.9 的 Windows 10/11 x64 便携发行包，内置 CUDA 12.8、Triton、FlashAttention-2 与 GGUF/FP8 量化运行时，宣称免配置全局 Python 环境即可直接启动。提供浏览器端 WebUI（127.0.0.1:7860）与 OpenAI 兼容 API 端点两种入口，模型、LoRA 与工作流 JSON 集中于单一便携目录，参数经 settings/runtime.json 调整。安装通过发布页的引导命令或离线 zip 包完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免全局 Python 环境冲突，解压/引导即用的便携发行包
- GGUF 与 FP8 低显存量化，面向 8GB–24GB NVIDIA RTX 显卡
- 一键启动本地 WebUI 与 OpenAI 兼容 API 端点
- FlashAttention-2 与 SageAttention 加速内核

## 适用场景

- 在 Windows 本地离线运行人声/伴奏分离
- 低显存 RTX 显卡上以量化模式运行分离模型
- 通过本地 API 端点集成到现有工作流

## 场景标签

 · 领域:音频/媒体工具

## 证据(README 行号)

> L11: **Ultimate Vocal Remover UVR5** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled w
> L17: - **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-

## 星数曲线

```mermaid
xychart-beta
    title "sawmatrix/ultimate-vocal-remover-uvr5-local-ai 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 57 --> 194
    line [183, 68]
```

2026-12-03 183 → 2026-12-04 68（-115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `198e718b40ad` · [字段定义](../../DATASET.md)*
