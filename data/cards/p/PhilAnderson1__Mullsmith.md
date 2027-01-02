# PhilAnderson1/Mullsmith

⭐ 10 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/PhilAnderson1/Mullsmith) · 个人维护

**自托管多用户 AI 助手：单 Go 可执行文件接入本地/云端模型**

以单个 Go 可执行文件交付的自托管 Web 助手：浏览器访问，连接运行中的模型服务器或托管 provider 后即可对话。支持文件与图像处理、网页搜索、沙箱化代码执行（带审批控制）并生成可下载结果；内置端点与模型目录，提供推理（thinking）控制；可接入本地/远程 MCP 服务器并支持用户以 OAuth 关联自己的服务账号。会话与文件保存在用户自有服务器上，支持多用户独立账户与注册邀请制；内置 HTTPS 可直接对互联网提供服务，无需反向代理，无独立数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个自包含 Go 可执行文件，无独立数据库
- 沙箱化代码执行与审批控制，支持文件/图像与网页搜索
- MCP 服务器接入与用户 OAuth 服务账号连接
- 内置 HTTPS 服务与多用户账户隔离

## 适用场景

- 在自有 Linux 服务器上给家人/团队部署一个私有多用户 AI 助手
- 通过浏览器在 PC/平板/手机上使用带代码执行和文件处理的助手
- 接入本地模型服务器或 MCP 工具并保持数据留在本地

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **A self-hosted web interface for AI models and tools.**
> L31: and a running model server or supported hosted provider.

## 星数曲线

```mermaid
xychart-beta
    title "PhilAnderson1/Mullsmith 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 6, 7, 9, 10, 10]
```

2026-12-06 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `33a1e85107bc` · [字段定义](../../DATASET.md)*
