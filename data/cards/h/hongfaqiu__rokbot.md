# hongfaqiu/rokbot

⭐ 420 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/hongfaqiu/rokbot) · [官网](https://rokbot.cosfoc.com) · 组织维护 · 中文 README

**自托管多 Bot AI 工作空间，六端客户端+沙箱云电脑**

自称 GrokBot 的本地复刻版：私有化部署的多 Bot AI 工作空间，每个 Bot 拥有独立人设、Markdown 持久记忆与专属模型路由（API key + OAuth 热重载 + 最多 12 路回退）。支持沙箱 Debian 桌面（boxd）、noVNC 接管、实时语音与屏幕视觉、Canvas 标注、插件平台与 Tailcat 远程访问。提供 Web/Electron/macOS/Windows/iOS/Android 六端客户端，部署分容器/主机/远程池/无沙箱四种模式，最小 1C/512M。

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

- 多 Bot 团队：群组房间 @mention 委派、Markdown 记忆与上下文压缩
- 沙箱 Linux 桌面（boxd）+ noVNC 接管 + 最多 8 个并发 Fork 桌面
- 模型路由混用 API key 与 OAuth 2.1 DCR 登录（OpenAI/Claude/Gemini/Qwen 等）
- 六端原生客户端共享同一协议，38 种语言，R2 delta OTA 更新

## 适用场景

- 在自有服务器上搭建私有多 Bot 助手团队
- 让 Bot 在沙箱桌面中执行浏览器/文档自动化任务
- 跨手机与桌面实时语音对话并共享屏幕视觉
- 通过插件平台与 Webhook 扩展自定义工作流

## 场景标签

`AI 助手` `多智能体` `语音 Agent` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: **RokBot** isn't another thin chat wrapper. It's a cleanroom, self-hosted **multi-bot AI operating system** built f
> L66: - **🤖 Autonomous Multi-Bot Teams & Durable Memory**: Living organic avatars, group rooms with `@mention` delegation
> L76: RokBot cleanly separates its control plane (`@rokbot/host`) from its execution backend (`box`), scaling from a tiny

## 星数曲线

```mermaid
xychart-beta
    title "hongfaqiu/rokbot 星数(近 26 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 173 --> 442
    line [195, 215, 237, 252, 265, 279, 285, 301, 311, 313, 316, 315, 318, 327, 329, 331, 333, 336, 338, 339, 340, 343, 357, 368, 377, 420]
```

2026-12-01 195 → 2026-12-30 420（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `eff6bf2a35db` · [字段定义](../../DATASET.md)*
