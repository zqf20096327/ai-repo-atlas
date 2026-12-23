# gabrielbacha/MCP-Manager-GUI

⭐ 18 · 推送 2026-12-10 · [GitHub](https://github.com/gabrielbacha/MCP-Manager-GUI) · [官网](https://www.mindfulapps.xyz/mcp?utm_source=github&utm_medium=referral&utm_campaign=github_mcp&utm_content=repo_homepage) · 组织维护

**管理多个 MCP 客户端配置文件的桌面 GUI 工具**

MCP Toggle 是一款桌面应用，用于管理 MCP server 定义及受支持的 MCP 客户端的配置文件。写入客户端配置前会生成私有备份，并展示替换定义前后的预览；密钥通过 Electron safeStorage 加密，状态保存在本地。可按需打开并关闭一次 MCP 会话来检查服务器，结果仅反映该时刻状态而非持续健康度；内置不自动更新的服务器目录快照。源码私有，本仓库仅存放公开描述。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 MCP 客户端统一管理服务器定义与配置文件
- 写入前自动备份并提供替换前后预览
- 密钥用 Electron safeStorage 加密，状态保存在本机
- 按需打开/关闭 MCP 会话进行单次检查

## 适用场景

- 集中维护多个 MCP 客户端的 server 配置
- 修改 MCP 配置前保留备份并核对变更
- 按需验证某个 MCP server 是否可建立会话

## 场景标签

 · 领域:AI 生态/开发工具

## 证据(README 行号)

> L3: MCP Toggle is a desktop app that manages MCP server definitions and the configuration files of supported MCP clients
> L13: The source code is private. This repository holds the public description.

## 星数曲线

```mermaid
xychart-beta
    title "gabrielbacha/MCP-Manager-GUI 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a195c21c45de` · [字段定义](../../DATASET.md)*
