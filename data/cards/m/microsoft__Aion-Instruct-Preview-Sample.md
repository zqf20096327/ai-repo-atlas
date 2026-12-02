# microsoft/Aion-Instruct-Preview-Sample

⭐ 48 · PowerShell · NOASSERTION · 推送 2026-11-02 · [GitHub](https://github.com/microsoft/Aion-Instruct-Preview-Sample) · 组织维护

**Windows Copilot+ PC 上运行 Aion Instruct 端侧模型的示例聊天应用**

WinUI 3 桌面示例应用，在 ARM64 Snapdragon、x64 Intel Lunar Lake 与 x64 AMD Ryzen AI Copilot+ PC 上运行 AionInstructPreview 端侧语言模型，提供聊天、图片描述、文本智能与 LoRA 验证四个标签页；流式输出并显示首响应延迟与更新速率。仅面向开发者验证，明确禁止交付给终端用户；要求 NPU 执行提供程序（QNN/OpenVINO/VitisAI），无 CPU 回退；输出含符合 EU AI Act 的隐形水印。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 四个独立功能：聊天、图片描述、文本智能、LoRA 验证
- 文本智能内置摘要/改写/转表格等任务适配器
- 加载本地 safetensors LoRA 并做基础模型与 LoRA 对比
- Bootstrap.ps1 一键安装运行时、构建并启动应用

## 适用场景

- 在 Copilot+ PC 上验证 Aion Instruct 模型栈的行为与流式表现
- 加载自己训练的 LoRA 适配器与基础模型对比生成结果
- 为自有应用接入 Aion Instruct Preview 做前期开发验证

## 场景标签

 · 领域:端侧 AI 推理/开发者示例

## 证据(README 行号)

> L3: A WinUI 3 desktop chat app that runs against the **AionInstructPreview** on-device language model on
> L4: ARM64 Snapdragon, x64 Intel Lunar Lake, and x64 AMD Ryzen AI Copilot+ PCs. Text chunks stream into the bubble as
> L8: Four independent tabs: **Chat**, **Describe image**, **Text intelligence**, and **LoRA validation**.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Aion-Instruct-Preview-Sample 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-12-02"]
    y-axis "stars" 36 --> 49
    line [37, 38, 37, 39, 40, 41, 42, 44, 45, 48, 48]
```

2026-10-29 37 → 2026-12-02 48（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e798d66ac3a0` · [字段定义](../../DATASET.md)*
