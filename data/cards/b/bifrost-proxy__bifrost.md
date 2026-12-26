# bifrost-proxy/bifrost

⭐ 189 · Rust · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/bifrost-proxy/bifrost) · [官网](https://bifrost-proxy.github.io/) · 组织维护 · 中文 README

**给开发者与 Coding Agent 用的 AI 友好代理服务器**

用 Rust 编写、灵感来自 Whistle 的 HTTP/HTTPS/SOCKS5 代理服务器，提供请求拦截、规则改写、TLS 拦截、QuickJS 脚本扩展、流量查看与模糊搜索、请求重放、Breakpoint 断点编辑及 Web UI 管理，覆盖类似 Postman 的请求管理与验证能力。面向开发者调试与 Agent 集成场景：可安装内置 Agent Skills 供 Coding Agent 自主管理代理，并支持飞书/微信机器人。macOS/Windows 提供桌面 App，Linux 为 CLI-only。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议内核：HTTP/1.1-3、HTTPS、SOCKS5、Shadowsocks、Trojan、Hysteria 2、TUIC v5、WireGuard 入口
- 规则引擎支持路由、请求/响应改写、注入、限速、Mock 与 QuickJS 脚本沙箱
- 流量模糊搜索、一键重放与 Breakpoint 编辑后续传
- 提供 bifrost/browser-use/computer-use 等 Agent Skills 供 Coding Agent 管理

## 适用场景

- 开发调试时抓包、改写和 Mock 请求与响应
- 配置代理让 Coding Agent 自主管理流量与规则
- 手机设备信任 CA 后进行 HTTPS 抓包排查

## 场景标签

 · 领域:网络工具/开发调试

## 证据(README 行号)

> L14: Bifrost 是一个用 Rust 编写的高性能，AI 友好的代理服务器，灵感来源于 Whistle。它提供请求拦截、规则修改、TLS 拦截、脚本扩展、流量查看、请求重放以及 Web UI 管理能力。
> L89: # 安装内置全部 Agent Skills（bifrost、bifrost-browser-use、bifrost-computer-use）到标准 Agent 目录
> L112: - 规则引擎：支持路由、请求/响应改写、注入、延迟、限速、Mock、脚本处理

## 星数曲线

```mermaid
xychart-beta
    title "bifrost-proxy/bifrost 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 172 --> 190
    line [173, 174, 175, 176, 178, 182, 184, 186, 187, 188, 189]
```

2026-11-27 173 → 2026-12-26 189（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ea1fbbf7a623` · [字段定义](../../DATASET.md)*
