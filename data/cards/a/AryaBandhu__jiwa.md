# AryaBandhu/jiwa

⭐ 350 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/AryaBandhu/jiwa) · [官网](https://www.instagram.com/aru_code/) · 个人维护

**Windows/Mac 语音桌面助手：说出指令即看屏操作**

面向普通用户的免手操作桌面语音助手，支持印地语、英语与 Hinglish 唤醒（"Hey Jiwa"，Windows 端本地语音识别唤醒）。它读取屏幕内容定位按钮、链接与搜索框，按名称点击控件、开关应用、排列窗口、执行最多 8 步顺序任务，并可截图、发邮件草稿。依赖用户自备的 AI API key（Gemini Live、OpenAI、OpenRouter 等）。Windows 提供安装包与便携版，macOS 提供 Apple Silicon dmg；Windows 构建未签名、Mac 未公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕感知点击：按名称定位控件并在目标移动后重新查找
- 支持 Hindi/English/Hinglish 指令与后续追问（"thoda aur"）
- 最多 8 步顺序任务、2-4 窗口布局与任务队列
- API key 加密存于本地，桌面上下文共享默认关闭

## 适用场景

- 双手不便时语音操控电脑开关应用和打字
- 用 Hinglish 口语指令搜索 YouTube 并播放音乐
- 语音截图并附到 Gmail 草稿中发送
- 语音排列多窗口工作区并执行连续步骤

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: Control your desktop in **Hindi, English or Hinglish**. Ask Jiwa to open an app, type a note or scroll through a pag
> L65: 2. **Connect an AI.** Go to **Connections → Add API key**. Jiwa works best with **Gemini Live**: get a key from Goo

## 星数曲线

```mermaid
xychart-beta
    title "AryaBandhu/jiwa 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 384
    line [10, 139, 231, 350]
```

2026-12-18 10 → 2026-12-21 350（+340）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4b023ac7b284` · [字段定义](../../DATASET.md)*
