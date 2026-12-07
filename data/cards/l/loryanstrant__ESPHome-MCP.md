# loryanstrant/ESPHome-MCP

⭐ 40 · Python · MIT · 推送 2026-10-27 · [GitHub](https://github.com/loryanstrant/ESPHome-MCP) · 个人维护

**让 MCP 客户端管理 ESPHome 设备的 WebSocket 协议服务器**

面向 ESPHome 2026.6+ Device Builder 面板的 MCP 服务器，通过复刻面板的 WebSocket 命令协议，提供 16 个工具：设备清单、YAML 读取/编辑/校验、日志流、连通性诊断、崩溃回溯解码、配置迁移/搜索及编译烧录。因 ESPHome 2026.10 内置了自带 MCP 端点，本项目的定位转为诊断补充件（6 个工具无内置等价物），并计划将工具上游化后退役仓库。凭据自 `.env` 读取，自身 `:8080` 端口无认证，需避免暴露在不可信网络。由 kdkavanagh/esphome-mcp 分叉而来，重写了传输层。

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

- 16 个 MCP 工具覆盖设备清单、YAML 编辑校验、日志流与诊断
- 6 个内置端点没有的工具：日志流、连通性探测、回溯解码、配置迁移/搜索、按版本 schema
- 支持 ESPHome 2026.6 起 WebSocket 命令协议（逆向并经实测验证）
- Docker 部署带 MCP 握手健康检查

## 适用场景

- 让 Claude 等 MCP 客户端列出、读取、编辑并校验 ESPHome 设备配置
- 对设备做连通性诊断和崩溃回溯解码
- 批量搜索所有设备配置并迁移旧版 YAML 键名

## 场景标签

 · 领域:智能家居/IoT 运维工具

## 证据(README 行号)

> L3: An MCP server for the **ESPHome "Device Builder"**
> L6: speaking the dashboard's WebSocket command protocol.
> L10: built-in server: six of its tools have no built-in equivalent, and it stays useful for

## 星数曲线

```mermaid
xychart-beta
    title "loryanstrant/ESPHome-MCP 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-23", "2026-11-25", "2026-12-06", "2026-12-07"]
    y-axis "stars" 32 --> 41
    line [33, 36, 37, 38, 39, 40, 40]
```

2026-11-07 33 → 2026-12-07 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b7b3763aea1e` · [字段定义](../../DATASET.md)*
