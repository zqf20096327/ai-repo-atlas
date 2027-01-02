# vuachuotpro/CAedit

⭐ 6 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vuachuotpro/CAedit) · [官网](https://caedit.freedev.app/) · 个人维护 · 中文 README

**本地 AI 自动剪辑工具：分析素材并导出 CapCut 桌面版工程**

CAedit 是面向 macOS 与 Windows 的自动视频剪辑与素材整理应用，运行本地 AI 流水线（ASR、ForcedAligner、VLM、OCR）分析原始素材，剪除空段、结构化剪辑，自动检测 LOG 素材并应用 DeLog .cube LUT 还原色彩，最终生成原生 CapCut 桌面版工程文件。默认面向 AI Agent 工作流（Antigravity、Claude），也支持将生成的缩略帧与预设提示词粘贴到 Gemini、ChatGPT Web 等 AI 聊天界面使用。提供 4 个主题包与质检步骤（qc-draft）。安装方式：macOS 用脚本打包 CAedit.app，Windows 提供 1-click 安装器或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 AI 流水线（ASR/ForcedAligner/VLM/OCR）分析素材，原始视频不上传
- 自动检测 LOG 素材（Sony S-Log3、Apple Log、DJI D-Log M 等）并应用 .cube LUT
- 直接生成原生 CapCut 桌面版工程文件
- 支持 AI Agent（Antigravity/Claude）端到端剪辑与 AI Chat 两种模式

## 适用场景

- 把原始拍摄素材自动剪辑成 CapCut 可直接打开的工程
- 对 LOG 素材批量还原 DeLog 色彩
- 让 AI Agent 依照手册端到端完成粗剪
- 多机位素材与外录音频的同步剪辑

## 场景标签

`工作流自动化` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L8: **CAedit v2.1** is an AI-powered auto video editor and footage organizer that exports timelines directly to **CapCut
> L13: **CAedit v2.1** runs a local AI pipeline (ASR, ForcedAligner, VLM, OCR, ASMR) to analyze raw footage on your machin
> L19: - **Automated Footage Filtering & CapCut Export:** Analyzes video clips locally, cuts dead air, structures the edit

## 星数曲线

```mermaid
xychart-beta
    title "vuachuotpro/CAedit 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-19 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `039104aee3f8` · [字段定义](../../DATASET.md)*
