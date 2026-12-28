# microsoft/OmniParser

⭐ 25,718 · Jupyter Notebook · CC-BY-4.0 · 推送 2026-11-25 · [GitHub](https://github.com/microsoft/OmniParser) · 组织维护

**将 UI 截图解析为结构化元素的 GUI Agent 屏幕解析工具**

微软发布的屏幕解析工具，将用户界面截图解析为结构化、易理解的元素，提升 GPT-4V 等视觉模型在界面对应区域生成准确定位动作的能力。包含交互区域检测模型（基于 YOLOv9-E）与图标功能描述模型（caption），权重托管在 Hugging Face。提供 demo.ipynb 示例与 Gradio Demo；配套 OmniTool 可在 Windows 11 虚拟机中用自选视觉模型控制屏幕。安装需克隆仓库后用 conda 创建环境并 pip 安装依赖；早期版本模型权重沿用 AGPL 许可，V2 检测与描述模型为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`maintenance` — 距上次 push 90.3 天,年发版 0,10 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 平台:WINDOWS · 协议:—

## 能力要点

- 将 UI 截图解析为结构化元素供视觉模型定位操作
- YOLOv9-E 交互区域检测 + 图标功能描述模型（MIT 许可）
- OmniTool 支持 OpenAI/DeepSeek/Qwen/Anthropic 等模型控制 Windows 11 VM
- 提供 HuggingFace Space 在线 Demo 与 Gradio 本地 Demo

## 适用场景

- 为 GUI Agent 提供屏幕元素的检测与描述，辅助界面定位
- 用 OmniParser+OmniTool 构建领域 Agent 的训练数据管线
- 通过 HuggingFace Space 在线试用屏幕解析效果

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **OmniParser** is a comprehensive method for parsing user interface screenshots into structured and easy-to-underst
> L17: - [2025/2] We introduce OmniTool: Control a Windows 11 VM with OmniParser + your vision model of choice. OmniTool s

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/OmniParser 星数(近 26 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 25643 --> 25724
    line [25649, 25654, 25661, 25666, 25668, 25667, 25668, 25671, 25672, 25680, 25681, 25682, 25681, 25682, 25683, 25687, 25688, 25689, 25692, 25694, 25697, 25702, 25710, 25712, 25717, 25718]
```

2026-11-29 25,649 → 2026-12-28 25,718（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-26 · 置信度 high · 依据 README sha `c46762878b35` · [字段定义](../../DATASET.md)*
