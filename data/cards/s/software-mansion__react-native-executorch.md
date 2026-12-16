# software-mansion/react-native-executorch

⭐ 1,827 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/software-mansion/react-native-executorch) · [官网](https://executorch.swmansion.com) · 组织维护

**React Native 开发者在手机本地运行 AI 模型的推理库**

基于 Meta 的 ExecuTorch 运行时的 React Native 库，让模型在用户手机上直接推理，无需网络请求。提供两层架构：面向 LLM、计算机视觉、语音、嵌入等任务的 use<Task> 钩子，以及用 TypeScript 构建自定义流水线的低层张量运算接口。内置预导出模型目录（Hugging Face 集合），也支持加载自己的 .pte 模型。需要 React Native 新架构、RN 0.83+/Expo SDK 55+，Expo Go 不支持。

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

- 纯本地推理：模型下载后零网络依赖，数据不出设备
- XNNPACK/Core ML/MLX/Vulkan/QNN 多后端硬件加速
- use<Task> 任务钩子与 TypeScript 低层自定义流水线双层架构
- 预导出模型目录，支持接入自定义 .pte 模型

## 适用场景

- 在 React Native 应用中离线运行 LLM 对话
- 手机端本地 OCR、目标检测、语音转文字
- 对隐私有要求、不允许数据上云的移动 AI 功能

## 场景标签

`语音合成` `目标检测` `OCR` · 领域:内容生成

## 证据(README 行号)

> L11: **React Native ExecuTorch** is an on-device AI inference library for React Native, powered by ExecuTorch — Meta's o
> L31:  - **Ready-to-use Task Hooks (`use<Task>`)**: Out-of-the-box support for LLMs, computer vision, speech, and embeddi
> L65: > - **React Native 0.83+** or **Expo SDK 55+** with Development Builds (**Expo Go is not supported** due to custom 

## 星数曲线

```mermaid
xychart-beta
    title "software-mansion/react-native-executorch 星数(近 19 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1789 --> 1830
    line [1792, 1793, 1792, 1794, 1795, 1796, 1798, 1799, 1800, 1801, 1803, 1804, 1811, 1822, 1823, 1825, 1826, 1827, 1827]
```

2026-11-17 1,792 → 2026-12-16 1,827（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c406a92a3954` · [字段定义](../../DATASET.md)*
