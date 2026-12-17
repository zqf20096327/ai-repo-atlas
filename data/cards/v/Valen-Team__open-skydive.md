# Valen-Team/open-skydive

⭐ 273 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**语音/文字控制桌面的开源跨平台工具，带点击审核**

基于 Electron 的桌面自动化工具：用户用语音或文字下达指令，语音识别本地运行，OCR 定位界面元素，可用 DeepSeek 等视觉模型执行桌面操作；每次点击前由用户审核，移开指针即暂停。提供 macOS（Apple silicon）、Windows x64、Linux x64 安装包及源码运行方式；桌面控制在 macOS/Windows 为实验性，Linux 需 X11，Wayland 下仅能用练习画布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音识别本地运行，支持英语与普通话
- OCR 定位菜单元素，无需 API key 的本地命令模式
- 每次点击前用户审核，移开指针暂停、Esc 退出
- 可接入 DeepSeek 视觉模型，Single/Dual 两种模式

## 适用场景

- 用语音指示编辑幻灯片、照片排序等桌面操作
- 让模型在浏览器页面中查找并输入内容
- 在练习画布上体验桌面任务后再启用真实控制

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8:  Control your desktop as you speak. Speak in English or Mandarin, or type a request. Speech recognition runs locally
> L82: 1. **Choose a mode.** Start with **Single** and enter your DeepSeek API key. By default, **Dual** also shares works
> L86: **Pause or exit.** Review the target before each click. Keystrokes go to the focused window. Move the pointer to pa


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bdf7bcbf8493` · [字段定义](../../DATASET.md)*
