# software-mansion/react-native-executorch

⭐ 1,822 · TypeScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/software-mansion/react-native-executorch) · [官网](https://executorch.swmansion.com) · 组织维护

**React Native 端侧 AI 推理库：离线运行 LLM/视觉/语音模型**

基于 Meta ExecuTorch 运行时的 React Native 端侧推理库，让应用在手机上直接运行模型，无网络调用、完全离线。内置预导出模型目录（计算机视觉、语言模型、语音合成、转录等），来自其 Hugging Face 集合，也支持接入自有 .pte 模型。架构分两层：use<Task> 任务钩子提供开箱即用的 LLM/视觉/语音/嵌入支持并自动缓存，底层暴露 TypeScript 张量操作与原生算子供自定义管线。要求 RN 新架构、RN 0.83+ / Expo SDK 55+ 开发构建（不支持 Expo Go）。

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

- 多后端硬件加速：XNNPACK(CPU)、Core ML/MLX(Apple Silicon)、Vulkan(Android GPU)、QNN(Snapdragon NPU)
- use<Task> 任务钩子覆盖 LLM、视觉、语音、嵌入，自动缓存与生命周期管理
- 预导出模型目录 + 支持接入自有 .pte 模型构建自定义管线
- 附带供 AI 编码代理使用的 consumer skill（npx skills add 安装）

## 适用场景

- 在 React Native 应用中离线运行 LLM 对话、OCR 或语音转录
- 对数据隐私有要求的移动端 AI 功能（数据不出设备）
- 将自有 PyTorch 模型导出为 .pte 并嵌入移动管线

## 场景标签

`语音合成` `目标检测` `OCR` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L11: **React Native ExecuTorch** is an on-device AI inference library for React Native, powered by ExecuTorch — Meta's o
> L30: - **Two-Layer Architecture**:

## 星数曲线

```mermaid
xychart-beta
    title "software-mansion/react-native-executorch 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1788 --> 1825
    line [1791, 1792, 1793, 1792, 1794, 1795, 1796, 1798, 1799, 1800, 1801, 1803, 1804, 1811, 1822, 1822]
```

2026-11-12 1,791 → 2026-12-11 1,822（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `371a376338f8` · [字段定义](../../DATASET.md)*
