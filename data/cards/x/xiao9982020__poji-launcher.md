# xiao9982020/poji-launcher

⭐ 4 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xiao9982020/poji-launcher) · 个人维护 · 中文 README

**本地优先的 AI 角色对话工作室：双角色同屏与积木自动化**

单人本地应用，由 Python 标准库 HTTP 服务加原生 HTML/CSS/JS 界面构成，角色、会话与 API Key 均存于本机，无需账号与云数据库。核心是 AI 角色聊天，支持双角色同屏、Scratch 风格积木编排行为、角色 AI 生图（失败回退联网搜图）、MIDI 编曲、世界电视台/电台、SSH 终端等小组件。对话走任意 OpenAI Chat Completions 兼容接口，密钥由用户自填；核心零构建、仅依赖 Python 标准库，SSH/桌面控制等功能依赖可选的 paramiko 等包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 双角色同屏，A/B 各自独立历史、表情、场景与积木程序
- Scratch 风格积木：事件/动作/逻辑/状态/侦测/变量
- AI 生图与联网搜图自动回退；内置 CRT/老胶卷/VCD 等 8 个滤镜
- Web Audio 合成 27 个 Roland 风格音色，13 种编曲风格

## 适用场景

- 在本机搭建和管理 AI 角色扮演对话
- 用积木给角色编排自动化行为与场景切换
- 让角色在对话中生成背景图或编曲
- 通过对话让角色控制电视/电台播放和 SSH 执行命令

## 场景标签

`聊天机器人` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L3: > 一个本地运行、可以“搭积木”的 AI 角色对话工作室：双角色同屏、Scratch 风格自动化、CRT/胶片/VCD 滤镜、MIDI 编曲、世界电视台、世界电台搜索、SSH 终端、角色 AI 生图与联网搜图回退。
> L10: Poji launcher 是一个**单人本地应用**：一个 Python 标准库 HTTP 服务 + 原生 HTML/CSS/JS 界面，所有角色、会话、故事线和 API Key 都只保存在你的电脑上。它把“AI 角色聊天”做成
> L213: - OpenAI 兼容对话与视觉模型；自然口语约束、内心 OS、AI 表演导演（表情/情绪/场景）

## 星数曲线

```mermaid
xychart-beta
    title "xiao9982020/poji-launcher 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `5ad58d54abed` · [字段定义](../../DATASET.md)*
