# CilantroPU/CilantroTab

⭐ 23 · Rust · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/CilantroPU/CilantroTab) · [官网](https://github.com/CilantroPU/CilantroTab/releases) · 个人维护 · 中文 README

**本地多环境指纹浏览器：隔离配置+原生代理协议+AI Agent API**

基于 Rust/Tauri 2 与自编译 Chromium 指纹内核的桌面客户端，管理多个浏览器环境：每个环境拥有独立配置目录、指纹参数与 sing-box 代理出口，支持 VLESS/AnyTLS/Hysteria2/TUIC 等分享链接直贴。功能含环境编号管理、出口探测、健康检查、指纹控制、环境导出迁移。面向需要多账号隔离运营的用户；通过默认关闭、带 token 鉴权的本地 API 与 CDP 接口供 AI Agent 创建配置并接管页面，附 SKILL.md 指南。无服务器、无遥测；构建包未签名，macOS/Windows 首次运行需手动放行。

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

- 原生接入 VLESS/AnyTLS/Hysteria2/TUIC 等协议，每环境独立 sing-box 出口
- 自编译 Chromium 150 指纹内核，每环境指纹独立且跨启动稳定
- 本地 API 覆盖全部配置操作，CDP 端口固定供 Playwright/Puppeteer 直连
- 健康检查：出口漂移、时区/语言对齐、WebRTC 泄漏实测、指纹碰撞

## 适用场景

- 多账号运营时为每个环境隔离指纹与代理出口
- 让本地 AI Agent 通过 API 创建配置并用 CDP 驱动页面自动化
- 在本地管理代理节点分享链接并检测多环境出口冲突

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A local multi-environment fingerprint browser client with **native support for modern encrypted proxy protocols such
> L24: - **AI agent access** — the local API covers every profile operation: create, read, update, delete, start / stop, b

## 星数曲线

```mermaid
xychart-beta
    title "CilantroPU/CilantroTab 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 24
    line [5, 6, 11, 13, 14, 15, 16, 17, 19, 20, 22, 23, 23]
```

2026-12-05 5 → 2027-01-01 23（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2a362c6d1afa` · [字段定义](../../DATASET.md)*
