# bifrost-proxy/bifrost

⭐ 189 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/bifrost-proxy/bifrost) · [官网](https://bifrost-proxy.github.io/) · 组织维护 · 中文 README

**面向开发者的 Rust 代理服务器：抓包改包并可用 Agent 管理规则**

用 Rust（Tokio + Hyper）编写的 HTTP/HTTPS/SOCKS5 代理服务器，灵感来自 Whistle。核心能力包括请求/响应拦截与改写、TLS 解密（CA 证书生成与按域名签发）、规则引擎（路由、Mock、延迟、限速、脚本）、流量查看与模糊搜索、请求重放、Breakpoint 编辑，以及内置 Web UI 管理端。提供 CLI 与 macOS/Windows 桌面端两种形态，安装脚本会自动安装并信任 CA 证书；通过内置 Agent Skills 与 Codex/Claude Code 等 CLI Runner 集成，支持 Coding Agent 自主管理代理规则。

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

- 多协议代理：HTTP/1.1、HTTP/2、HTTP/3、SOCKS5、Shadowsocks、Trojan、Hysteria 2、TUIC v5、WireGuard 入口等
- TLS 拦截：CA 证书生成、按域名动态签发、按规则选择拦截/透传
- 规则引擎与 QuickJS 脚本沙箱，支持路由、改写、注入、Mock、限速
- 内置 Agent Skills（bifrost/browser-use/computer-use），可由 CLI Agent 调用管理

## 适用场景

- 开发调试时抓包、改写请求响应并一键重放
- 用规则对移动端设备流量做分流与 Mock
- 让 Coding Agent 通过 Skills 自主配置和管理代理规则
- 以类 Postman 方式管理和验证 API 请求

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Bifrost 是一个用 Rust 编写的高性能，AI 友好的代理服务器，灵感来源于 Whistle。它提供请求拦截、规则修改、TLS 拦截、脚本扩展、流量查看、请求重放以及 Web UI 管理能力。
> L89: # 安装内置全部 Agent Skills（bifrost、bifrost-browser-use、bifrost-computer-use）到标准 Agent 目录
> L95: ASR Daily Agent 支持把日报拆成独立研究问题，由明确配置的 Codex、Traex、Claude Code 或自定义 CLI Runner 执行。ChatGPT Web Runner 已移除；迁移说明。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `43dfe07b4feb` · [字段定义](../../DATASET.md)*
