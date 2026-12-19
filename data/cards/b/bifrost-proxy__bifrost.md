# bifrost-proxy/bifrost

⭐ 184 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/bifrost-proxy/bifrost) · [官网](https://bifrost-proxy.github.io/) · 组织维护 · 中文 README

**Rust 编写的 AI 友好 HTTP/HTTPS 代理服务器，供开发者抓包调试**

用 Rust（Tokio + Hyper）实现的本地代理服务器，支持 HTTP/1.1、HTTP/2、HTTP/3、HTTPS、SOCKS5、WebSocket、SSE、gRPC 协议，提供 TLS 拦截（CA 证书动态签发）、规则引擎（路由/改写/Mock/限速）、基于 QuickJS 的脚本沙箱、流量查看与请求重放，并内置 Web UI 管理。与 AI 的集成方式：提供 `bifrost install-skill` 安装 Agent Skills，以及 ASR Daily Agent 流水线，可将日报任务交给 Codex、Claude Code 等外部 CLI Runner 执行。提供 CLI 与 macOS/Windows 桌面应用两种形态。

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

- 多协议代理与 TLS 拦截（CA 证书生成、按域名签发）
- 规则引擎支持路由、改写、Mock、断点暂停编辑
- 基于 QuickJS 的脚本沙箱与请求重放
- 通过 Agent Skills 与外部 CLI Runner（Codex/Claude Code）集成

## 适用场景

- 抓包查看和修改本地或移动端设备的 HTTP/HTTPS 流量
- 用规则 Mock 接口响应、调试上游服务
- 通过 Agent Skills 让 Coding Agent 自主管理代理配置

## 场景标签

 · 领域:网络工具/开发调试

## 证据(README 行号)

> L14: Bifrost 是一个用 Rust 编写的高性能，AI 友好的代理服务器，灵感来源于 Whistle。它提供请求拦截、规则修改、TLS 拦截、脚本扩展、流量查看、请求重放以及 Web UI 管理能力。
> L82: ## 和AI集成
> L85: bifrost install-skill -y

## 星数曲线

```mermaid
xychart-beta
    title "bifrost-proxy/bifrost 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19"]
    y-axis "stars" 169 --> 185
    line [170, 171, 172, 173, 174, 175, 176, 178, 182, 184]
```

2026-11-20 170 → 2026-12-19 184（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b498159e64f8` · [字段定义](../../DATASET.md)*
