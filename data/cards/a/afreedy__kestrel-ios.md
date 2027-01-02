# afreedy/kestrel-ios

⭐ 18 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/afreedy/kestrel-ios) · [官网](https://kestrel-lyart-ten.vercel.app) · 个人维护

**语音控制 iPhone/iPad 的开源 iOS 智能体应用**

Kestrel 是一个 iOS/iPadOS 应用，用户以语音下达指令，应用截取屏幕图像并转换为操作（点击、滑动、输入、切换应用），在设备端完成语音转文字，把文字与屏幕截图发送给用户已订阅或自建的 AI 服务，由其规划多步操作并逐步执行校验。应用本身以源码形式分发，需在 Apple Silicon Mac 上用 Xcode 自行构建安装，无 TestFlight/App Store 版本。README 提示当前为早期开发者 alpha，存在误操作风险且调用期间屏幕内容会发送给所连接的 AI 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音指令驱动的屏幕操作（点击、滑动、输入、切换应用）
- 支持 Claude Code、Codex、ChatGPT 订阅、多家 API 或自建 OpenAI 兼容服务器作为后端
- 语音在设备端转为文字，多步规划并在执行中校验屏幕状态
- 支持 Action 按钮、控制中心、灵动岛等入口启动

## 适用场景

- 免手操作 iPhone，如播放视频、查找附近咖啡店
- 在计算器等应用中代为执行多步操作
- 通过 Mac 端版本语音控制 Mac 并可经 USB/Wi-Fi 用 MCP 工具操作 iPhone

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Say what you want. Kestrel taps, swipes, types and switches apps on your iPhone or iPad, using the AI you already p
> L19: - **Uses the AI you have.** Claude Code, Codex or Antigravity on your Mac, a ChatGPT plan, an API key, or your own 

## 星数曲线

```mermaid
xychart-beta
    title "afreedy/kestrel-ios 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 19
    line [3, 4, 7, 13, 18, 18]
```

2026-12-27 3 → 2027-01-02 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ef4230390352` · [字段定义](../../DATASET.md)*
