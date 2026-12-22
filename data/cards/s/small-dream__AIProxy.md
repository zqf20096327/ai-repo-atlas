# small-dream/AIProxy

⭐ 14 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/small-dream/AIProxy) · [官网](https://github.com/small-dream/AIProxy) · 个人维护 · 中文 README

**给开发者的开源桌面抓包工具，支持 AI Agent 经 MCP 分析会话**

基于 Tauri 2 + Rust 的跨平台抓包与代理调试桌面工具，覆盖 HTTP / HTTPS / HTTP/2 / WebSocket 捕获、MITM 解密、Protobuf / gRPC 解码、请求重放、Rewrite 规则、断点与弱网模拟，以及 HAR 导入导出与移动端证书引导。通过本地 MCP stdio sidecar 将会话交给 Codex、Claude Code、Cursor 等 Agent 做检索、对比与授权后的受控操作；数据保留本地，权限与脱敏可配置。另提供无界面 CLI 用于终端与 CI。面向开发者、测试工程师与平台团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MITM 解密 HTTPS，支持 HTTP/2、SSE、WebSocket 与 Protobuf / gRPC 解码
- 内置 MCP stdio sidecar，供编码 Agent 检索、对比、重放会话
- Rewrite / Map Local / Script（QuickJS）/ 断点 / 弱网注入
- Windows / macOS / Linux 三平台安装包与 aiproxy-headless 无界面模式

## 适用场景

- 排查接口故障时让 AI Agent 直接读取真实会话证据
- 移动端 App 的 HTTPS 流量抓包与证书安装
- 用断点、改写与弱网模拟做接口联调
- 在 CI 中以无界面方式抓包并接入 MCP 客户端

## 场景标签

 · 领域:开发者工具/网络调试

## 证据(README 行号)

> L5: AIProxy 是面向开发者、测试工程师与平台团队的开源桌面抓包与代理调试工具。基于 Tauri 2 + Rust 构建，在本地完成 HTTP / HTTPS / HTTP/2 / WebSocket 抓包、Protobuf / g
> L38: 如果你正在寻找 **Charles、Proxyman、Whistle 等工具的开源桌面替代**，或者想让 Claude Code、Codex、Cursor 等编码 Agent 直接参与接口排障，可以从下面三步开始。无需注册账号，也
> L70: > **本地优先，权限可控。** MCP 以本地 stdio sidecar 运行，不开放网络端口；审计日志只记录元数据。读取权限、控制权限和脱敏策略由你配置，新配置默认不开启原文明文读取、WebSocket 读取、重放与各类控制

## 星数曲线

```mermaid
xychart-beta
    title "small-dream/AIProxy 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-21 14 → 2026-12-22 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `4b3758161505` · [字段定义](../../DATASET.md)*
