# zai-org/GLM-V

⭐ 2,414 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/zai-org/GLM-V) · 组织维护 · 中文 README

**GLM 系列开源视觉语言模型：图像视频理解与多模态推理**

开源 GLM-4.6V、GLM-4.5V、GLM-4.1V 系列视觉语言模型的官方仓库，提供 Hugging Face 与 ModelScope 权重下载（含 FP8、GGUF 与 Flash 轻量版）。README 介绍 Grounding 输出格式、GUI Agent 提示模板、桌面助手示例（vlm-helper），并给出 SGLang、vLLM、Transformers 本地部署指引，以及 LLaMA-Factory 微调的数据组织方式。4.6V 支持 128k 上下文与原生 Function Calling。README 声明 2026/09 起仓库停止维护，后续讨论迁移至 GLM-5 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GLM-4.6V/4.5V/4.1V 系列权重在 Hugging Face 与 ModelScope 提供，含 FP8 与 9B Flash 版
- 支持 Grounding：按描述定位目标并输出归一化边界框坐标
- 本地部署支持 SGLang、vLLM、Transformers 与 Ascend NPU 平台
- 提供 GUI Agent 提示模板示例与桌面助手应用（vlm-helper）

## 适用场景

- 对图像、视频、长文档进行理解与多模态推理
- 基于截图定位 UI 元素并构建 GUI 自动化流程
- 用 LLaMA-Factory 对 GLM-V 模型做微调

## 场景标签

`多模态` `GUI 自动化` `微调` · 领域:效率与自动化

## 证据(README 行号)

> L23: **This open-source repository contains our `GLM-4.6V`, `GLM-4.5V` and `GLM-4.1V` series models.** For performance a
> L107: The GLM-V series supports deployment with the following frameworks. Feel free to try them out:

## 星数曲线

```mermaid
xychart-beta
    title "zai-org/GLM-V 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2408 --> 2415
    line [2410, 2409, 2411, 2412, 2411, 2412, 2411, 2413, 2411, 2413, 2414, 2414]
```

2026-12-03 2,410 → 2027-01-02 2,414（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6339f86d0e34` · [字段定义](../../DATASET.md)*
