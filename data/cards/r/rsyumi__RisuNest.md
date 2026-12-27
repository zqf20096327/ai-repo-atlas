# rsyumi/RisuNest

⭐ 17 · TypeScript · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/rsyumi/RisuNest) · 个人维护

**面向桌面与移动端的原生 AI 角色扮演聊天应用**

从 RisuAI fork 而来的 AI 聊天应用，基于 Tauri 2 + Svelte 5 + Rust 构建，支持 Windows、macOS、Linux、Android、iOS。用户可接入不同 AI 提供商进行角色对话，本地存储角色卡、聊天与媒体，支持 lorebook、regex/Lua 脚本与 Plugin API v3 插件。附带的 Sync 组件为独立 Rust 守护进程，实现多设备库同步，并支持 WebDAV/S3/Google Drive 云备份。安装包未签名，iOS 为需侧载的未签名 IPA；不兼容旧版 Plugin API v2/2.1 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 Windows/macOS/Linux/Android/iOS 的原生安装包分发
- 本地角色/聊天/媒体库，支持 lorebook 与 regex、Lua 脚本
- 独立 Rust 守护进程 Sync 实现多设备同步与端点自动重发现
- WebDAV、S3、Google Drive 云备份，支持导入 RisuAI 备份迁移

## 适用场景

- 在手机和电脑上与不同 AI 提供商做角色扮演对话
- 多设备之间同步同一份角色与聊天库
- 把现有 RisuAI 的数据备份迁移过来继续使用

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L19: RisuNest is an AI chat application forked from RisuAI, available for Windows, macOS, Linux, Android, and iOS. Chat 
> L63: - **Chat Customization:** Use lorebooks, regex scripts, Lua scripts, and Plugin API v3 plugins.

## 星数曲线

```mermaid
xychart-beta
    title "rsyumi/RisuNest 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-27"]
    y-axis "stars" 10 --> 17
    line [11, 12, 14, 15, 16, 16]
```

2026-11-28 11 → 2026-12-27 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `68b9e084e5b2` · [字段定义](../../DATASET.md)*
