# software-mansion/react-native-executorch

⭐ 1,801 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/software-mansion/react-native-executorch) · [官网](https://executorch.swmansion.com) · 组织维护

**React Native 端侧 AI 推理库：零联网离线运行模型**

基于 Meta ExecuTorch 运行时的 React Native 端侧推理库，让模型在手机本地运行，零网络调用、完全离线、数据不出设备。内置预导出模型目录（计算机视觉、LLM、语音合成、转录等），经 Hugging Face 集合分发，也可接入自定义 .pte 模型。两层架构：use<Task> 任务钩子开箱即用，或用 TypeScript 底层张量操作构建自定义流水线。要求 React Native 0.83+/Expo SDK 55+ 开发构建与新版架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生硬件加速后端：XNNPACK(CPU)、Core ML/MLX、Vulkan、QNN
- 预导出模型目录 + 自定义 .pte 模型接入
- use<Task> 任务钩子覆盖 LLM、视觉、语音、嵌入任务
- 纯 TypeScript 底层张量操作构建自定义流水线

## 适用场景

- 在 React Native 应用中离线运行 LLM 对话
- 手机端本地目标检测/OCR/语音转录
- 处理隐私敏感数据且不允许上云的推理场景
- 接入自研 PyTorch 模型导出的 .pte 文件

## 场景标签

`语音合成` `OCR` `目标检测` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11: **React Native ExecuTorch** is an on-device AI inference library for React Native, powered by ExecuTorch — Meta's o
> L31:  - **Ready-to-use Task Hooks (`use<Task>`)**: Out-of-the-box support for LLMs, computer vision, speech, and embeddi
> L32:  - **Lower-level Runtime & Custom Orchestration**: Build custom pipelines entirely in TypeScript using low-level te

## 星数曲线

```mermaid
xychart-beta
    title "software-mansion/react-native-executorch 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1772 --> 1803
    line [1782, 1783, 1774, 1789, 1788, 1791, 1792, 1793, 1792, 1794, 1795, 1796, 1798, 1799, 1800, 1801]
```

2026-11-01 1,782 → 2026-12-04 1,801（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `92c952458a8e` · [字段定义](../../DATASET.md)*
