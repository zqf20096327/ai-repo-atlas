# kangarooking/Ta

⭐ 71 · C# · MIT · 推送 2026-11-17 · [GitHub](https://github.com/kangarooking/Ta) · 个人维护 · 中文 README

**给日常截图用户的 AI 原生截图工具：取字、翻译、长截图、钉图**

基于 Swift/AppKit 的 macOS 截图工具（Windows 预览版为 .NET 8 移植），将截图、OCR、AI 识图、翻译、长截图、钉图与标注整合在一条操作链路中。OCR 支持 Apple Vision、PaddleOCR 离线增强包及用户自行部署的视觉服务；多模态识图支持 OpenAI-compatible、Azure OpenAI、Anthropic Claude 与 Google Gemini 协议，API Key 存于 macOS Keychain，云端处理前明确提示。另提供 ta CLI、Agent Skill 与 DeepSeek Harness 插件，使 Agent 可将 Ta 作为视觉输入层调用。macOS 版提供通用 DMG，未完成 notarization；AI 美化功能仍在开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 OCR（Apple Vision/PaddleOCR）优先，云端识图需用户确认上传
- 截图翻译支持原图文字替换与双语对照，定位与合成在本地完成
- 滚动长截图含自动拼接、固定区域消除与 ±1/±10px 接缝修正
- 提供 ta CLI、Agent Skill 与 dsh-ta 插件供 Agent 调用截图/OCR/翻译

## 适用场景

- 截图后直接提取文字、表格、公式与代码并复制
- 对英文界面截图一键翻译为中文
- 拼接网页或聊天窗口的滚动长图
- 把参考截图钉在屏幕上并做标注

## 场景标签

`OCR` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L13: **AI 原生截图工具：截图、取字、AI 识图、翻译、长截图、钉图与标注，一步完成。**
> L46: - **读出来**：使用本地 OCR 或多模态模型提取文字、表格、公式与代码；
> L107: - **多模态模型**：支持 OpenAI-compatible、Azure OpenAI、Anthropic Claude 与 Google Gemini 协议。

## 星数曲线

```mermaid
xychart-beta
    title "kangarooking/Ta 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-21", "2026-11-30"]
    y-axis "stars" 66 --> 72
    line [67, 68, 67, 68, 69, 71, 71]
```

2026-10-28 67 → 2026-11-30 71（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `413383a8e5db` · [字段定义](../../DATASET.md)*
