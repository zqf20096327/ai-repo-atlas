# sdcb/chats

⭐ 626 · C# · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sdcb/chats) · [官网](https://sdcb.ai/chats) · 个人维护 · 中文 README

**统一接入 22+ 模型服务商的 LLM 前端与 API 网关**

以 .NET（C#）+ TypeScript 实现的大语言模型前端与 API 网关，自托管部署后统一管理多个模型服务商接口。机制上提供 Chat Completions/Messages/Responses/Gemini 多协议兼容、Request Trace 全链路追踪、代码解释器（Docker 沙箱内执行代码/浏览器/Excel）、多模态输入输出，以及用户权限、余额控制、限流审计与 Keycloak SSO/短信登录。存储支持 SQLite/SQL Server/PostgreSQL，文件可存本地或 S3/OSS/Azure Blob。部署需 Docker，1.17.x 升级前需执行数据库迁移脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 Chat Completions/Messages/Responses/Gemini 协议的 API 网关
- Docker 沙箱代码解释器，内置浏览器、代码执行、Excel 等工具
- Request Trace 全链路追踪，定位入站/出站请求
- 支持 8 平台原生可执行文件与一条命令 Docker 部署

## 适用场景

- 统一管理多个模型服务商的接口与密钥
- 为企业内部部署带权限与余额控制的 LLM 网关
- 在聊天界面运行代码解释器处理 Excel 等任务

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L5: Sdcb Chats 是一个强大且灵活的大语言模型前端，支持 22+ 主流 AI 模型服务商。无论您是希望统一管理多种模型接口，还是需要一个简单易用的部署方案，Sdcb Chats 都能满足您的需求。
> L12: - 🔌 **API 网关**：Chat Completions/Messages 兼容，支持 Claude Code
> L13: - 🌐 **标准协议**：Chat Completions/Messages/Responses/Gemini，支持交错思考

## 星数曲线

```mermaid
xychart-beta
    title "sdcb/chats 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-16", "2026-12-21", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 623 --> 627
    line [624, 625, 626, 625, 624, 625, 626, 626]
```

2026-12-04 624 → 2027-01-02 626（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a1747958a89f` · [字段定义](../../DATASET.md)*
