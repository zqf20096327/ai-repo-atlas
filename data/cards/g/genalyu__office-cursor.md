# genalyu/office-cursor

⭐ 499 · Swift · MIT · 推送 2026-12-02 · [GitHub](https://github.com/genalyu/office-cursor) · 个人维护 · 中文 README

**在 macOS 的 PowerPoint/Word 中预览 AI 修改建议，Tab 采纳**

一款 macOS 菜单栏应用：用户提交修改要求或提供素材后，应用生成对 .pptx/.docx 的编辑建议，在 Office 应用内以预览面板展示（如照片的大小与位置），原幻灯片保持可编辑；按 Tab 或点击采纳后写入正文/幻灯片，Word 中可对照原文与建议确认写入。需要 macOS 13+、桌面版 PowerPoint 或 Word，以及已登录的 Codex CLI 或应用内配置的模型 API。Apple Silicon 提供预编译安装包，Intel Mac 需从源码构建，当前安装包未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 PowerPoint/Word 原生界面内预览修改建议并按 Tab 采纳
- 支持文字、布局与配图建议，采纳后对象可继续编辑
- 通过 Codex CLI 一句话安装，应用自动检查 GitHub 新版
- Office 在后台时继续准备建议，切回后重新核对当前页

## 适用场景

- 给项目简报幻灯片自动补图并核对位置与大小
- 在 Word 中逐条核对 AI 建议后写入正文
- 通过菜单栏面板暂停/恢复自动预测或提交修改要求

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L5: **在 PowerPoint 里预览下一步修改，按 Tab 采纳。**
> L37: 需要 macOS 13 或更高版本、桌面版 PowerPoint 或 Word，以及已登录的 Codex CLI 或在应用中配置的模型 API。预编译安装包适用于 Apple Silicon。

## 星数曲线

```mermaid
xychart-beta
    title "genalyu/office-cursor 星数(近 14 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 20 --> 542
    line [63, 108, 161, 204, 269, 293, 340, 411, 455, 469, 481, 487, 490, 499]
```

2026-11-30 63 → 2026-12-16 499（+436）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `635605c20011` · [字段定义](../../DATASET.md)*
