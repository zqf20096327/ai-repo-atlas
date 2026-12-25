# ProjectMIKA/GachaSwipe

⭐ 4 · JavaScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/ProjectMIKA/GachaSwipe) · [官网](https://www.gachaswipe.com) · 个人维护

**Layla Network 宿主的 AI 角色养成/约会/RP 单文件 WebView 应用**

面向 Layla Network 生态的单文件 WebView 小应用（React 18 + Vite 编译为一个 index.html），核心功能是 AI 角色发现、匹配与聊天/约会，附带视觉小说式群聊角色扮演、AI 桌游主持引擎和 AI 音乐制作 DAW。运行依赖 Layla 宿主环境（7.6.0+ 解锁带外侧信道，旧版本走内置 legacy 回退构建），数据以 SQLite/JSON 本地存储，无账号与遥测；含可选 18+ 成人内容模式，仅面向成年用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 WebView 应用：编译为无外部资源、无 CDN、本机运行的 index.html
- OOB 侧信道：背景 LLM 判定随带外消息传递，回复经 fail-closed 校验器把关
- Gacha 发现引擎（保底机制、SSR 注入、口味学习与 Spark 经济）与 P.U.R.R. 自定义 TTS 管线
- 附带 Cyberdeck DAW（AI 音乐制作）与 P.A.W.S. AI 桌游主持引擎

## 适用场景

- 在 Layla Network 宿主中安装并体验 AI 角色 swipe、匹配与聊天
- 与多个 AI 角色进行视觉小说式群聊与角色扮演
- 用内置 DAW 生成并母带处理 AI 音乐曲目

## 场景标签

`语音合成` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Welcome to **GachaSwipe**, the bleeding-edge AI-powered character discovery, chatting, and dating app for the Layla 
> L13: * **Character Discovery & Dating**: The core GachaSwipe experience. Swipe, match, and chat with a massive roster of
> L23: GachaSwipe is a single self-contained WebView mini-app for the Layla Network host — a modern React 18 + Vite build 

## 星数曲线

```mermaid
xychart-beta
    title "ProjectMIKA/GachaSwipe 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-03 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `dd30c87b2b83` · [字段定义](../../DATASET.md)*
