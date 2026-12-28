# bifrost-proxy/bifrost

⭐ 189 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/bifrost-proxy/bifrost) · [官网](https://bifrost-proxy.github.io/) · 组织维护 · 中文 README

**面向开发者的 Rust 代理服务器，支持拦截改写与 AI Agent 管理**

Bifrost 是用 Rust 编写的 HTTP/HTTPS/SOCKS5 代理服务器，灵感来自 Whistle。核心能力包括基于 Tokio+Hyper 的代理内核、TLS 拦截与动态签发证书、规则引擎（路由/改写/注入/限速/Mock/脚本）、Web UI 管理端、请求重放与 Breakpoint 调试，并提供类 Postman 的请求管理与验证。AI 集成部分提供 Agent Skills 安装命令与设备可用性检查；支持 CLI 与 macOS/Windows 桌面 App 两种形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议支持：HTTP/1.1、HTTP/2、HTTP/3、SOCKS5、Shadowsocks、Trojan、Hysteria 2、TUIC v5、WireGuard 入口等
- 规则引擎支持路由、请求/响应改写、注入、延迟、限速、Mock 与 QuickJS 脚本沙箱
- TLS 拦截：CA 证书生成、按域名动态签发、按规则选择拦截/透传
- 支持 bifrost install-skill 安装内置 Agent Skills，可由 Coding Agent 自主管理

## 适用场景

- 开发调试时抓包、查看与重放 HTTP 请求
- 用规则改写请求响应、Mock 接口
- 给手机等设备配置代理并检查证书信任
- 让 Coding Agent 通过 Skills 操作代理规则

## 场景标签

 · 领域:网络工具/开发调试

## 证据(README 行号)

> L14: Bifrost 是一个用 Rust 编写的高性能，AI 友好的代理服务器，灵感来源于 Whistle。它提供请求拦截、规则修改、TLS 拦截、脚本扩展、流量查看、请求重放以及 Web UI 管理能力。
> L89: # 安装内置全部 Agent Skills（bifrost、bifrost-browser-use、bifrost-computer-use）到标准 Agent 目录

## 星数曲线

```mermaid
xychart-beta
    title "bifrost-proxy/bifrost 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 172 --> 190
    line [173, 174, 175, 176, 178, 182, 184, 186, 187, 188, 189, 189]
```

2026-11-29 173 → 2026-12-28 189（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0b1d847e9921` · [字段定义](../../DATASET.md)*
