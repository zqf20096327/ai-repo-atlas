# bifrost-proxy/bifrost

⭐ 188 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/bifrost-proxy/bifrost) · [官网](https://bifrost-proxy.github.io/) · 组织维护 · 中文 README

**给开发者的 Rust 代理服务器，可由 Coding Agent 管理**

用 Rust 编写的 HTTP/HTTPS/SOCKS5 代理服务器，灵感来自 Whistle，提供请求拦截、规则改写、TLS 拦截、QuickJS 脚本沙箱、流量查看与模糊搜索、请求重放、Breakpoint 调试以及 Web UI 管理。通过 bifrost install-skill 安装 Agent skills，支持由 Codex、Claude Code 等 CLI Runner 执行的日报 Agent 流水线。提供脚本一键安装（含 CA 证书与桌面 App 自动安装）、npm 安装与 macOS/Windows 桌面包。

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

- 多协议代理：HTTP/1.1、HTTP/2、HTTP/3、SOCKS5、Shadowsocks、Trojan、Hysteria 2、TUIC v5 等
- 规则引擎支持路由、改写、注入、延迟、限速、Mock 与脚本处理
- 基于 QuickJS 的脚本沙箱（reqScript/resScript/decode）
- 支持 Coding Agent 安装 skills 并自主管理，请求管理与验证类似 Postman

## 适用场景

- 开发调试时抓包、改写请求并一键重放
- 用手机/平板配置代理并做证书信任可用性检查
- 让 Coding Agent 通过 skills 自主管理代理规则
- 管理 Mock、限速等接口调试规则

## 场景标签

 · 领域:开发工具/网络代理

## 证据(README 行号)

> L14: Bifrost 是一个用 Rust 编写的高性能，AI 友好的代理服务器，灵感来源于 Whistle。它提供请求拦截、规则修改、TLS 拦截、脚本扩展、流量查看、请求重放以及 Web UI 管理能力。
> L87: bifrost install-skill -y
> L90: ASR Daily Agent 支持把日报拆成独立研究问题，由明确配置的 Codex、Traex、Claude Code 或自定义 CLI Runner 执行。ChatGPT Web Runner 已移除；迁移说明。

## 星数曲线

```mermaid
xychart-beta
    title "bifrost-proxy/bifrost 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 171 --> 189
    line [172, 173, 174, 175, 176, 178, 182, 184, 186, 187, 188]
```

2026-11-26 172 → 2026-12-25 188（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `705664b2c24c` · [字段定义](../../DATASET.md)*
