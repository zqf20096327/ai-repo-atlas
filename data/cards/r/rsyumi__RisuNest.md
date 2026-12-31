# rsyumi/RisuNest

⭐ 17 · TypeScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/rsyumi/RisuNest) · 个人维护

**面向桌面与移动端的原生 AI 角色扮演聊天应用**

从 RisuAI fork 而来的 AI 聊天应用，基于 Tauri 2 + Svelte 5 + Rust 构建，覆盖 Windows/macOS/Linux/Android/iOS 五平台。用户可接入不同 AI 提供商进行角色扮演对话，本地存储角色卡、聊天与媒体，支持 lorebook、正则脚本、Lua 脚本与 Plugin API v3 插件扩展；提供独立的 Rust 守护进程 Sync 服务器做多设备库同步，并可经 WebDAV/S3/Google Drive 备份。发布二进制未签名，iOS 需侧载安装；不支持旧版 Plugin API v2/2.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一代码库产出 Windows/macOS/Linux/Android/iOS 原生安装包
- 本地角色/聊天/媒体库，支持 lorebook、正则、Lua 脚本与 Plugin API v3
- 独立 Rust 守护进程 Sync 服务器实现多设备库同步
- 从 RisuAI 备份文件迁移数据

## 适用场景

- 在手机和电脑上与多个 AI 提供商进行角色扮演对话
- 多设备间同步角色与聊天记录
- 用 Lua 脚本和插件自定义聊天行为

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L19: RisuNest is an AI chat application forked from RisuAI, available for Windows, macOS, Linux, Android, and iOS. Chat 
> L63: - **Chat Customization:** Use lorebooks, regex scripts, Lua scripts, and Plugin API v3 plugins.

## 星数曲线

```mermaid
xychart-beta
    title "rsyumi/RisuNest 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-28", "2026-12-31"]
    y-axis "stars" 10 --> 18
    line [11, 12, 14, 15, 16, 17, 17]
```

2026-12-02 11 → 2026-12-31 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `33a3723bdb5d` · [字段定义](../../DATASET.md)*
