# bifrost-proxy/bifrost

⭐ 187 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bifrost-proxy/bifrost) · [官网](https://bifrost-proxy.github.io/) · 组织维护 · 中文 README

**给开发者与 Agent 用的 Rust 代理服务器，可拦截改写流量**

用 Rust（Tokio + Hyper）编写的 HTTP/HTTPS/SOCKS5 代理服务器，灵感来源于 Whistle。核心能力包括请求拦截与改写、TLS 拦截（CA 证书动态签发）、规则引擎（路由/Mock/限速/延迟）、QuickJS 脚本沙箱、流量查看与模糊搜索、请求重放、Breakpoint 调试，以及内置 Web UI 管理。AI 集成部分支持安装 Agent skills 并由 Codex、Claude Code 等 CLI Runner 执行研究流水线。提供 CLI 与 macOS/Windows 桌面 App，Linux 为 CLI-only。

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

- 多协议支持：HTTP/1.1、HTTP/2、HTTP/3、SOCKS5、Shadowsocks、Trojan、Hysteria 2、TUIC v5、WireGuard 等
- 规则引擎支持路由、请求/响应改写、Mock、限速，脚本沙箱基于 QuickJS
- TLS 拦截：CA 证书生成、按域名动态签发、按规则选择拦截/透传
- bifrost install-skill 一键安装 AI skills，支持 Codex/Claude Code 等自定义 CLI Runner

## 适用场景

- 抓包调试移动端或桌面应用的 HTTP/HTTPS 流量
- 用规则改写、Mock 接口响应辅助前后端联调
- 重放和模糊搜索历史流量排查线上问题
- 让 Coding Agent 通过 skills 管理代理规则

## 场景标签

 · 领域:开发工具/网络代理

## 证据(README 行号)

> L14: Bifrost 是一个用 Rust 编写的高性能，AI 友好的代理服务器，灵感来源于 Whistle。它提供请求拦截、规则修改、TLS 拦截、脚本扩展、流量查看、请求重放以及 Web UI 管理能力。
> L84: ## 和AI集成
> L87: bifrost install-skill -y
> L90: ASR Daily Agent 支持把日报拆成独立研究问题，由明确配置的 Codex、Traex、Claude Code 或自定义 CLI Runner 执行。ChatGPT Web Runner 已移除；迁移说明。

## 星数曲线

```mermaid
xychart-beta
    title "bifrost-proxy/bifrost 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 171 --> 188
    line [172, 173, 174, 175, 176, 178, 182, 184, 186, 187]
```

2026-11-25 172 → 2026-12-24 187（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `48b3e1621992` · [字段定义](../../DATASET.md)*
