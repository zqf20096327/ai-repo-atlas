# bifrost-proxy/bifrost

⭐ 186 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bifrost-proxy/bifrost) · [官网](https://bifrost-proxy.github.io/) · 组织维护 · 中文 README

**面向开发者的 AI 友好代理服务器：抓包、改写规则与 Agent 管理**

用 Rust 编写的 HTTP/HTTPS/SOCKS5 代理服务器，灵感来源于 Whistle，基于 Tokio + Hyper。提供请求拦截、TLS 拦截（CA 动态签发）、规则引擎（改写/注入/Mock/脚本）、流量查看与请求重放，内置 Web UI 管理界面。面向做接口调试与流量分析的开发者，提供类 Postman 的请求管理与验证能力，并支持安装 Agent Skill 供 Coding Agent 自主管理，以及桌面 App（macOS/Windows）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议支持：HTTP/1.1、HTTP/2、HTTP/3、SOCKS5、Shadowsocks、Trojan、Hysteria 2、TUIC v5 等
- TLS 拦截：CA 证书生成、按域名动态签发、按规则选择拦截/透传
- 规则引擎与 QuickJS 脚本沙箱，支持断点编辑请求/响应
- bifrost install-skill 安装 AI skills，支持 Codex/Claude Code 等 CLI Runner

## 适用场景

- 抓包调试移动端和浏览器的 HTTPS 流量
- 用规则对接口做 Mock、改写和请求重放
- 让 Coding Agent 通过 skills 自主管理代理配置

## 场景标签

 · 领域:开发工具/网络代理

## 证据(README 行号)

> L14: Bifrost 是一个用 Rust 编写的高性能，AI 友好的代理服务器，灵感来源于 Whistle。它提供请求拦截、规则修改、TLS 拦截、脚本扩展、流量查看、请求重放以及 Web UI 管理能力。
> L87: bifrost install-skill -y
> L102: - 高性能代理内核：基于 Tokio + Hyper，支持高并发与连接复用

## 星数曲线

```mermaid
xychart-beta
    title "bifrost-proxy/bifrost 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22"]
    y-axis "stars" 171 --> 187
    line [172, 173, 174, 175, 176, 178, 182, 184, 186]
```

2026-11-23 172 → 2026-12-22 186（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `97a48123e56c` · [字段定义](../../DATASET.md)*
