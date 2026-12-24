# makenwjz/Loryx

⭐ 5 · TypeScript · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/makenwjz/Loryx) · 个人维护 · 中文 README

**面向小说创作者的本地优先 AI 多 Agent 写作工作区**

Loryx 是一个本地优先、跨平台的 AI 长篇小说写作工作区，覆盖 Android（Java/SAF 宿主）与 Windows（Win32 + WebView2 宿主）。核心机制包括主编/专职写手双 Agent 分工流水线、本地 0-Token 去 AI 味体检、故事大纲板与世界设定星图可视化，以及兼容 OpenAI 兼容 API、Stable Diffusion WebUI/Forge 与 ComfyUI 的统一生图引擎。文稿与设定全部保存在本机，离线可用；通过 Bun 脚本从源码构建 APK 与 Windows 便携包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主编+专职写手双 Agent 流水线与酒馆预设三档作用域隔离
- 本地 0-Token 去 AI 味体检（高频套话、弱副词密度、对话占比）
- 统一生图引擎支持 OpenAI 兼容 API、SD WebUI/Forge 与 ComfyUI
- 世界设定星图、伏笔进度轨与 SillyTavern 角色卡解析入库

## 适用场景

- 在手机/电脑上离线连载长篇小说并管理世界设定
- 用双 Agent 流水线从大纲派单到成文与去 AI 味精修
- 调用本机 ComfyUI/SD 服务为章节生成插画与封面

## 场景标签

`AI 写作` `多智能体` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **面向 Android 与 Windows 的本地优先长篇小说写作与开放式多 Agent 创作工作区**
> L16: **Loryx** 是一个专为长篇小说连载创作者打造的**本地优先（Local-First）、跨平台 AI 协同写作工作区**。所有作品文稿、世界设定、伏笔账本、大纲结构与对话历史全部保存在用户本机，离线可用、隐私可控，同时通过统
> L35: ### 2. 「主编 + 专职写手 + 0-Token 体检」双脑写稿流水线

## 星数曲线

```mermaid
xychart-beta
    title "makenwjz/Loryx 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-24"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-12 5 → 2026-12-24 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3f0f5ad53035` · [字段定义](../../DATASET.md)*
