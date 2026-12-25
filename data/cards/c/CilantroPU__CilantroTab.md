# CilantroPU/CilantroTab

⭐ 20 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/CilantroPU/CilantroTab) · [官网](https://github.com/CilantroPU/CilantroTab/releases) · 个人维护 · 中文 README

**本地多环境指纹浏览器，供用户与 AI agent 管理隔离环境**

本地运行的桌面指纹浏览器客户端（WebView2 承载本地页面），每个环境拥有独立 profile 目录、独立指纹参数与独立代理出口。原生解析 VLESS/AnyTLS/Hysteria2/TUIC 等分享链接并由 sing-box 拨号，无需单独代理客户端。对 AI agent 提供本地 API（profile 增删启停）与固定 CDP 端口，Playwright/Puppeteer 可直连接管页面，附 SKILL.md 供 agent 读取；API 默认关闭、监听 127.0.0.1 且需 token。Windows 提供构建脚本，Linux 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生解析 VLESS/AnyTLS/Hysteria2/TUIC 等分享链接，每环境独立 sing-box 出口
- 基于 fingerprint-chromium 148 的每环境种子派生指纹隔离（Canvas/WebGL/音频等）
- 本地 API + 固定 CDP 端口供 agent 接管页面，附 SKILL.md 接入指南
- 零遥测、无服务器、代理链接仅存本地目录

## 适用场景

- 多账号运营时为每个环境配置独立指纹与代理出口
- 让 AI agent 通过 API/CDP 自动创建环境并接管页面操作
- 校验代理出口的 IP、语言、时区一致性

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A local multi-environment fingerprint browser client with **native support for modern encrypted proxy protocols such
> L7: **Not just for humans — for AI agents too.** CilantroTab exposes a complete local API and CDP debugging access: an a
> L12: - **AI agent access** — the local API covers every profile operation: create, read, update, delete, start / stop, b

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `de2eda18caa1` · [字段定义](../../DATASET.md)*
