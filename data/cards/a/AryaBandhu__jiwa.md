# AryaBandhu/jiwa

⭐ 400 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AryaBandhu/jiwa) · [官网](https://www.instagram.com/aru_code/) · 个人维护

**用印地语/英语语音控制 Windows 和 Mac 桌面的开源助手**

基于 Electron 的桌面语音控制工具，用户说 "Hey Jiwa" 唤醒后，可用印地语、英语或 Hinglish 指令打开应用、移动鼠标点击按钮、滚动页面、输入文字、排列窗口和保存截图。唤醒词由 Windows 语音识别本地识别；任务执行需在设置中接入 Gemini、OpenRouter 或 OpenAI 的 API key，key 加密存于本机。v0.9.2 提供脚本化命令与真实桌面操作，支持 Approvals 确认模式与 Esc 中止，面向希望免手操作电脑的 Windows/macOS 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Hindi/English/Hinglish 语音指令驱动真实桌面操作（点击、滚动、窗口排列、截图）
- "Hey Jiwa" 唤醒词由 Windows 语音识别本地识别，唤醒前音频不出本机
- API key 经操作系统安全存储加密，仅发送给所选 AI 提供商
- 提供 Approvals 确认模式与 Esc 紧急停止

## 适用场景

- 双手占用时用语音打开应用、切换和排列窗口
- 口述让浏览器滚动页面、点击按钮完成操作
- 语音打开记事本并口述记录笔记

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5: Control your Windows PC or Mac by voice in **Hindi, English or Hinglish**.
> L13: Jiwa opens Chrome, scrolls, chooses the right Review button, types and saves a trip note, moves the window left, sa
> L65: - **Your API key stays on your computer.** It is encrypted with your operating system's secure storage and never le

## 星数曲线

```mermaid
xychart-beta
    title "AryaBandhu/jiwa 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 439
    line [10, 139, 231, 350, 400]
```

2026-12-18 10 → 2026-12-22 400（+390）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `96dd7305ca2d` · [字段定义](../../DATASET.md)*
