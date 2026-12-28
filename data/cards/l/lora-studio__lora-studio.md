# lora-studio/lora-studio

⭐ 5 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/lora-studio/lora-studio) · [官网](https://github.com/lora-studio/lora-studio/releases) · 组织维护

**本地优先桌面工作台：准备图像数据集并配置 LoRA 训练**

基于 Tauri v2 + React + FastAPI 的本地桌面应用，分三个模块：Dataset Studio 提供虚拟化图库、自动打标（WD14 v3、JoyCaption Beta One）、ONNX YOLO 人脸/人物检测裁剪、超分与去重；Training Studio 通过隔离 uv 环境一键安装 ostris/ai-toolkit，生成校验后的 YAML 配置并流式监控训练日志与 loss；System Dashboard 提供 GPU/CPU/RAM 实时遥测与匿名诊断包导出。Windows/Linux/macOS 提供预构建安装包，另支持无头 Linux 通过 install.sh 部署到云端 GPU。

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

- 数据集自动打标、智能裁剪、超分与去重的后台流水线
- 托管安装 ostris/ai-toolkit 并生成校验 YAML（含 dry-run）
- 训练日志 SSE 流式输出、中间样本预览与 loss 图表
- GPU/VRAM 温度功耗实时遥测与故障自动分类（CUDA OOM、门控仓库等）

## 适用场景

- 为 LoRA 训练整理、打标并清洗本地图像数据集
- 在图形界面中配置并监控 ai-toolkit 训练任务
- 在 RunPod/Vast.ai 等云端 GPU 上远程运行训练工作台
- 按显卡 VRAM 自动筛选可用的模型与量化配置

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L20: - **Automated Pipelines:** Background workers for **auto-tagging & captioning** (WD14 v3, JoyCaption Beta One), **s
> L27: - **One-Click Engine Setup:** Managed installation and health verification of ostris/ai-toolkit inside its own isol
> L35: - **Real-Time Telemetry:** Live monitoring for GPU (VRAM usage, compute utilization, temperature, power), CPU, RAM,

## 星数曲线

```mermaid
xychart-beta
    title "lora-studio/lora-studio 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-26 5 → 2026-12-28 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `434f9feaa472` · [字段定义](../../DATASET.md)*
