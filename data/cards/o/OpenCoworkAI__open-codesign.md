# OpenCoworkAI/open-codesign

⭐ 8,380 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/OpenCoworkAI/open-codesign) · [官网](https://opencoworkai.github.io/open-codesign/) · 组织维护 · 中文 README

**给设计者的本地优先 AI 设计工作台：提示词生成可编辑原型**

开源、本地优先的 AI 设计工作台（Electron 桌面应用），将提示词、本地文件与设计系统转化为可编辑的原型、幻灯片、营销视觉与帧驱动动效视频。每个设计对应本地文件夹（App.jsx、HTML/CSS、DESIGN.md），由长驻 agent 循环与确定性可视化编辑器共同支撑，可直接在 JSX/HTML 预览上编辑而不消耗 LLM token。BYOK 接入 20+ 提供商，支持一键导入 Claude Code/Codex 配置。安装包未签名，macOS Sequoia 需手动处理 Gatekeeper。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK 接入 20+ 提供商（含本地 Ollama 与 OpenAI 兼容中转），一键导入 Claude Code/Codex 配置
- 确定性可视化编辑器：直接编辑 JSX/HTML 预览的文本、样式、属性，无需 LLM 往返
- 六种导出格式（HTML/PNG/PDF/PPTX/ZIP/Markdown）与帧驱动 Code-to-Video 时间线
- DESIGN.md 设计系统库：25 套离线品牌样板板与从 CSS/Tailwind/DTCG 代码库提取 token

## 适用场景

- 从提示词生成交互原型并在本地文件夹中继续编辑
- 用设计系统生成多页幻灯与营销视觉并导出 PPTX/PDF
- 在离线或本地模型环境下做 prompt-to-design 工作

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: > An open-source, local-first AI design workbench for interactive prototypes, slide decks, motion videos, and design
> L30: **Open CoDesign is an open-source, local-first AI design workbench** that turns prompts, local files, and design sy
> L32: Unlike cloud-only generators, every design lives in a local workspace (`App.jsx`, HTML/CSS, assets, `DESIGN.md`) ba

## 星数曲线

```mermaid
xychart-beta
    title "OpenCoworkAI/open-codesign 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8247 --> 8392
    line [8259, 8265, 8269, 8286, 8310, 8312, 8315, 8320, 8323, 8325, 8326, 8334, 8341, 8345, 8347, 8351, 8350, 8351, 8355, 8358, 8361, 8365, 8367, 8369, 8374, 8378, 8380]
```

2026-11-27 8,259 → 2026-12-26 8,380（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f5c8775602ee` · [字段定义](../../DATASET.md)*
