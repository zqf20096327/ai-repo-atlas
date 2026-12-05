# RockxyApp/Rockxy

⭐ 1,531 · Swift · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/RockxyApp/Rockxy) · [官网](https://rockxy.io) · 组织维护

**macOS 开发者的开源 HTTP/HTTPS 抓包调试代理**

用 Swift 编写的原生 macOS 流量调试应用，截取并检查来自任意 Mac 应用、CLI 或 iOS 设备的 HTTP/HTTPS/WebSocket/GraphQL 流量。功能覆盖多字段过滤、Focus Sets、按主机 TLS 解密、断点与改写、Map Local/Remote、屏蔽列表、网络限速、请求重放与对比、证书管理等。AI 部分包括本地证据分析辅助、可选 Ollama 或配置的模型（需确认后才发送脱敏数据），以及向 Claude Desktop/Cursor 等 MCP 客户端暴露只读工具的本地 MCP 服务器。AGPL-3.0 社区版，官方签名下载来自独立分发渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截取并检查 HTTP/HTTPS/WebSocket/GraphQL 流量，支持 iOS 设备与模拟器
- AI Assistant 提供本地证据分析，可选 Ollama 或已配置的模型，默认脱敏
- 本地 MCP 服务器向外部 AI 客户端暴露 20 个工具（10 个只读，10 个需显式开启写入权限）
- 断点、改写、Map Local/Remote、限速等流量操控能力

## 适用场景

- 调试移动端或桌面应用的 API 请求与响应
- Mock 响应、模拟故障与弱网环境验证应用行为
- 调试 LLM/Web3 类 API 流量并重放请求
- 让 Claude Desktop 等 AI 客户端读取抓包数据辅助排障

## 场景标签

 · 领域:开发工具/网络调试

## 证据(README 行号)

> L29:  Intercept, inspect, and modify HTTP/HTTPS/WebSocket/GraphQL traffic with a native Swift app you can inspect, build
> L88: - AI Assistant now investigates one or more selected requests with built-in local analysis, optional Ollama or conf
> L140: Let Claude Desktop, Claude Code, or another MCP client inspect captured traffic through ten read-only tools in Roc

## 星数曲线

```mermaid
xychart-beta
    title "RockxyApp/Rockxy 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1430 --> 1540
    line [1455, 1439, 1466, 1481, 1488, 1493, 1496, 1498, 1499, 1504, 1507, 1509, 1508, 1514, 1516, 1519, 1521, 1522, 1524, 1528, 1529, 1530, 1531]
```

2026-11-02 1,455 → 2026-12-05 1,531（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `9417f01cf374` · [字段定义](../../DATASET.md)*
