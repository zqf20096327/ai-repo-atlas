# itsrodio/lora-studio

⭐ 5 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/itsrodio/lora-studio) · [官网](https://github.com/itsrodio/lora-studio/releases) · 个人维护

**为 LoRA 训练者提供数据集整理、训练配置与硬件监控的本地桌面工作台**

本地优先的桌面应用，由 Tauri v2、React 与 FastAPI 构建。Dataset Studio 提供虚拟化图库、WD14/JoyCaption 自动打标、ONNX YOLO 智能裁剪、超分与去重流水线；Training Studio 通过隔离 uv 环境托管 ostris/ai-toolkit，提供模型目录、VRAM 预设、YAML 校验、SSE 日志流与 loss 图表监控；另有 GPU/CPU/RAM 实时遥测与脱敏诊断包导出。训练依赖外部 ai-toolkit 引擎，由本产品一键安装与健康检查。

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

- 自动打标（WD14 v3、JoyCaption Beta One）与 YOLO 智能裁剪流水线
- 托管安装 ostris/ai-toolkit 并提供 VRAM 感知预设与 dry-run 校验
- GPU/CPU/RAM 实时遥测与故障分类（CUDA OOM、限流、磁盘不足等）
- 提供 Windows/Linux/macOS 安装包及 headless Linux 一键安装脚本

## 适用场景

- 整理图片数据集并批量生成训练用描述
- 在本地 GPU 上配置并监控 LoRA 训练任务
- 在 RunPod/Vast.ai 云 GPU 上部署训练环境

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: **Local-first desktop workspace for preparing image datasets, configuring LoRA training runs, and monitoring hardwar
> L27: - **One-Click Engine Setup:** Managed installation and health verification of ostris/ai-toolkit inside its own isol
> L40: - **Lightweight & Fast:** Built with **Tauri v2** (Rust) featuring thin installers and built-in auto-updates.

## 星数曲线

```mermaid
xychart-beta
    title "itsrodio/lora-studio 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-21 4 → 2026-12-23 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d6c9639c17c9` · [字段定义](../../DATASET.md)*
