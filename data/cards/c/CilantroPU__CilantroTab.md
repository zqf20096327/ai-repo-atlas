# CilantroPU/CilantroTab

⭐ 20 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/CilantroPU/CilantroTab) · [官网](https://github.com/CilantroPU/CilantroTab/releases) · 个人维护 · 中文 README

**为多账号用户与 AI agent 提供本地指纹浏览器与代理隔离**

基于 Rust/Tauri 2 的本地多环境指纹浏览器客户端：每个环境拥有独立的浏览器配置目录、由自编译 Chromium 150 内核生成的独立指纹（Canvas、WebGL、音频等信号），并通过 sing-box 原生解析 VLESS、AnyTLS、Hysteria2、TUIC 等分享链接，实现一环境一代理出口。提供环境健康检查、协议探测、出口地理对齐等管理功能。同时暴露仅监听 127.0.0.1 的本地 API 与每个 profile 固定的 CDP 调试端口，供 Playwright、Puppeteer 等 agent 工具连接操控页面，默认关闭且需 token 认证。macOS 构建暂缓，Windows/Linux 可从源码构建或用 GitHub Actions 云端构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 sing-box 原生解析 VLESS/AnyTLS/Hysteria2/TUIC 等协议分享链接，一环境一出口
- 自编译 Chromium 150 指纹内核，每环境独立且稳定的指纹参数
- 本地 API + 固定 CDP 端口，供 agent 经 SKILL.md 指南创建 profile 并接管页面
- 代理链接仅存本地、零遥测，API 默认关闭且需 token

## 适用场景

- 在本地隔离环境中管理多账号浏览会话
- 让 AI agent 通过 CDP 自动化操控各环境中的页面
- 粘贴代理分享链接直接使用，免去单独代理客户端转换
- 检查各环境的出口漂移、WebRTC 泄漏与时区语言对齐

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A local multi-environment fingerprint browser client with **native support for modern encrypted proxy protocols such
> L7: **Not just for humans — for AI agents too.** CilantroTab exposes a complete local API and CDP debugging access: an a

## 星数曲线

```mermaid
xychart-beta
    title "CilantroPU/CilantroTab 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 21
    line [5, 6, 11, 13, 14, 15, 16, 17, 19, 20, 20]
```

2026-12-05 5 → 2026-12-25 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a75868c701d4` · [字段定义](../../DATASET.md)*
