# mattoddie/unifi-mcp

⭐ 11 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/mattoddie/unifi-mcp) · [官网](https://mcp.mattoddie.dev/unifi/) · 个人维护

**MCP server：让 Claude 等 AI 助手监控管理 UniFi 网络**

面向 Ubiquiti UniFi Network 的开源 Model Context Protocol server，提供 148 个工具、14 个 toolset，覆盖设备、客户端、交换端口/PoE、WiFi、防火墙、VPN、IDS/IPS、热点券等管理面，附带 5 个预制 prompt。默认只读，写操作需环境变量开启，删除需二次开关；写工具支持 dry_run 与字段级 diff，可用 JSON Lines 审计日志记录变更。通过证书指纹固定认证 UniFi 控制器（API key 或本地账号），支持 UniFi OS 控制台及旧版自托管 Network 应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 148 个工具、14 个 toolset 覆盖 UniFi 网络监控与管理
- 默认只读，写入/删除分级开关，支持 dry_run 预览与审计日志
- 单静态二进制无依赖：Homebrew、distroless Docker 镜像（约 22 MB）、.mcpb 一键包、多平台二进制
- 可按需暴露部分 toolset 以缩小模型上下文

## 适用场景

- 用自然语言查询家庭/小型办公网络的设备与客户端状态
- 让 AI 助手排查弱信号客户端并调整 AP 信道
- 审查防火墙规则、固件更新与异常事件
- 批量创建访客 WiFi 券或临时封禁设备

## 场景标签

 · 领域:网络运维/AI 工具集成

## 证据(README 行号)

> L7: An open-source Model Context Protocol server for Ubiquiti **UniFi Network**. It lets Claude and other AI assistants 
> L25: Ask about your network in plain English. The assistant picks from **148 tools** to look things up and, if you allow

## 星数曲线

```mermaid
xychart-beta
    title "mattoddie/unifi-mcp 星数(近 3 点)"
    x-axis ["2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2027-01-02 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `60a945149c10` · [字段定义](../../DATASET.md)*
