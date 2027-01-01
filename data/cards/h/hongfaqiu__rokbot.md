# hongfaqiu/rokbot

⭐ 432 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 组织维护 · 中文 README

**自托管多 Bot AI 工作台：6 平台原生客户端+沙箱电脑**

自托管的多 Bot AI 工作台：每个 Bot 可配置独立人设、Markdown 持久记忆与模型路由（API key + OAuth 热更新，最多 12 级 fallback），可挂载沙箱 Linux 桌面（Chromium/Playwright、noVNC 接管、最多 8 个并发桌面）。客户端覆盖 Web、Electron 桌面、SwiftUI iOS 与 Jetpack Compose Android，提供实时语音、屏幕视觉 CallBar、Teach by Demo 录制技能草稿、后台 CUA、MCP 统一桥接面板与插件平台。控制面（@rokbot/host）与执行后端（box）分离，支持容器/宿主/远程池/无 Box 四种部署模式，最低 1C/512M VPS 可运行纯聊天语音模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Bot 各自人设、Markdown 记忆与 API key+OAuth 2.1 模型路由（最多 12 级 fallback）
- 沙箱 Linux 桌面（boxd）：Chromium/Playwright、noVNC 接管、最多 8 个并发 Fork 桌面
- Teach by Demo：录制屏幕操作+语音讲解生成可运行技能草稿
- Web/macOS/Win/Linux/iOS/Android 六端原生客户端与 delta OTA 更新

## 适用场景

- 在自己服务器上部署私人 AI Bot 团队并跨设备使用
- 让 Bot 在沙箱桌面里操作浏览器完成表单类任务
- 通过录制演示教 Bot 学会可复用的操作流程
- 在手机上远程查看和操控编码会话终端

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L19: **RokBot** isn't another thin chat wrapper. It's a cleanroom, self-hosted **multi-bot AI operating system** built f
> L85: RokBot cleanly separates its control plane (`@rokbot/host`) from its execution backend (`box`), scaling from a tiny

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 218 --> 451
    line [237, 252, 265, 279, 285, 301, 311, 313, 316, 315, 318, 327, 329, 331, 333, 336, 338, 339, 340, 343, 357, 368, 377, 420, 426, 432]
```

2026-12-03 237 → 2027-01-01 432（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `25a68eaba0b0` · [字段定义](../../DATASET.md)*
