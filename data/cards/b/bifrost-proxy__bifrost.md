# bifrost-proxy/bifrost

⭐ 192 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/bifrost-proxy/bifrost) · [官网](https://bifrost-proxy.github.io/) · 组织维护 · 中文 README

**给开发者的 AI 友好代理服务器：拦截改写流量并支持 Agent 管理**

用 Rust 编写的 HTTP/HTTPS/SOCKS5 代理服务器，灵感来自 Whistle，提供请求拦截、规则改写、TLS 拦截、脚本扩展（QuickJS 沙箱）、流量查看、模糊搜索、请求重放与 Web UI 管理。AI 集成部分：可安装内置 Agent Skills（bifrost、bifrost-browser-use、bifrost-computer-use）供 Coding Agent 自主管理，并提供浏览器后台悬停、文本局部编辑等自动化操作。提供 macOS/Windows 桌面 App 与 CLI 两种形态，支持飞书与微信机器人。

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

- 多协议代理内核：Tokio + Hyper，支持 HTTP/3、SOCKS5、Shadowsocks、Trojan、Hysteria 2、TUIC v5、WireGuard 入口等
- 规则引擎支持路由、请求/响应改写、注入、延迟、限速、Mock 与 QuickJS 脚本处理
- 内置 Agent Skills（browser-use / computer-use）安装命令，供 Coding Agent 调用管理
- 提供类似 Postman 的请求管理与验证能力，支持重放与导入导出

## 适用场景

- 开发调试时抓包、改写请求响应、Mock 接口
- 让 Coding Agent 通过 skills 自主操作代理与浏览器任务
- 手机/平板设备配置代理并信任 CA 证书进行流量查看
- 用脚本和规则对上游请求做延迟、限速与断点编辑

## 场景标签

 · 领域:网络工具/开发调试代理

## 证据(README 行号)

> L16: Bifrost 是一个用 Rust 编写的高性能，AI 友好的代理服务器，灵感来源于 Whistle。它提供请求拦截、规则修改、TLS 拦截、脚本扩展、流量查看、请求重放以及 Web UI 管理能力。
> L105: - 高性能代理内核：基于 Tokio + Hyper，支持高并发与连接复用

## 星数曲线

```mermaid
xychart-beta
    title "bifrost-proxy/bifrost 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 174 --> 193
    line [175, 176, 178, 182, 184, 186, 187, 188, 189, 190, 191, 192, 192]
```

2026-12-04 175 → 2027-01-02 192（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ee3fabef5ba2` · [字段定义](../../DATASET.md)*
