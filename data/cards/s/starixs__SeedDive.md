# starixs/SeedDive

⭐ 30 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/starixs/SeedDive) · [官网](https://starixs.github.io/SeedDive/) · 个人维护 · 中文 README

**面向中文用户的 Mac 语音桌面助手：用普通话操控应用**

基于 Freefall 的 macOS 桌面语音智能体，语音理解、看图、规划与结果核对由 Doubao Seed 2.2 Turbo 通过火山方舟 Responses API 处理，本机负责安全检查与执行。支持指导、预演、后台、前台四种控制模式，可插话打断朗读并取消待执行动作，支持连续语音分句。需 macOS 14+、Xcode CLI Tools、Python 3.11+/uv 及方舟北京地域 API Key；Starixs 新增部分采用 PolyForm Noncommercial 1.0.0，限非商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指导/预演/后台/前台四种控制模式，操作前可查看拟执行步骤
- 连续语音检测再次开口即打断并取消待执行动作
- 通过 macOS 辅助功能或真实键鼠操作目标应用，支持仅共享单个应用
- 本机分句收音，不依赖额外云端语音识别或合成服务

## 适用场景

- 用普通话语音搜索、打开和收藏 Mac 应用里的内容
- 让助手指出界面控件位置，自己动手完成点击
- 在授权后由助手代为执行点击和输入操作

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L15: **SeedDive 是一款基于 Freefall 的中文 Mac 语音助手。** 选好共享应用，用普通话告诉豆包你想做什么。它可以看屏幕、指出控件、预演步骤，也可以在你授权后点击和输入。想自己动手时，选「指导」，让它指给你看。
> L17: **SeedDive is a Mandarin voice agent for macOS** built by Starixs. This desktop agent uses ByteDance Doubao Seed 2.
> L92: SeedDive 是一款能读懂图形界面的桌面智能体（GUI agent）。它通过火山方舟 Responses API 把画面、可用控件和普通话指令交给同一个模型。下面列出每个环节的实现与代码入口。逐步查看一轮请求的数据流

## 星数曲线

```mermaid
xychart-beta
    title "starixs/SeedDive 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 10 --> 31
    line [11, 22, 30]
```

2026-12-18 11 → 2026-12-20 30（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f468cc6ce13c` · [字段定义](../../DATASET.md)*
