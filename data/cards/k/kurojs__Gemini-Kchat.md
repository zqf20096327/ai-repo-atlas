# kurojs/Gemini-Kchat

⭐ 21 · QML · LGPL-2.1 · 推送 2026-11-14 · [GitHub](https://github.com/kurojs/Gemini-Kchat) · [官网](https://www.pling.com/p/2327619/) · 个人维护

**KDE Plasma 面板上的 Gemini 聊天小组件，支持文件操作与 TTS**

一个 KDE Plasma 6 plasmoid，通过 Google AI Studio API 将 Gemini 接入桌面：面板快捷聊天入口、多模型下拉选择、会话持久化与多会话管理。启用文件操作后，模型可列目录、读写文件并执行 shell 命令（以用户权限运行，无沙箱限制）。TTS 支持 ElevenLabs、OpenAI、espeak-ng、Piper、Speech Note 多供应商及音频缓存。UI 提供主题、颜色、字体、图标级自定义。安装依赖 kpackagetool6，使用需自配 Google AI Studio API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面板内直接与 Gemini 聊天，支持 17 个以上模型选择
- 模型可执行文件列目录、读写与 shell 命令（可开关，无沙箱）
- 5 个 TTS 供应商（云端+本地）及按供应商音频缓存
- 会话持久化与多会话管理

## 适用场景

- 在 KDE 桌面上不离开工作区快速向 Gemini 提问
- 通过对话让 AI 列目录、读文件、执行 shell 命令
- 为聊天回复配置云端或本地语音朗读
- 按个人喜好定制聊天界面主题与字体

## 场景标签

`AI 助手` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L4: Gemini-Kchat is a KDE Plasma plasmoid that integrates Google Gemini AI directly into your desktop. Chat with Gemini 
> L45: - Gemini can list directories, read files, and write files on your system

## 星数曲线

```mermaid
xychart-beta
    title "kurojs/Gemini-Kchat 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-04", "2026-12-23"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-24 20 → 2026-12-23 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8fea82467d0b` · [字段定义](../../DATASET.md)*
