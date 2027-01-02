# Kiwoom-Securities/Kiwoom-REST-API

⭐ 215 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Kiwoom-Securities/Kiwoom-REST-API) · [官网](https://openapi.kiwoom.com) · 组织维护

**给开发者和 AI agent 用的韩国券商 REST API 官方 SDK/CLI/MCP**

韩国 Kiwoom 证券官方仓库，提供覆盖韩股与美股 337 个 API 的三种使用方式：Python SDK（OAuth/REST/WebSocket 运行时）、PyPI 分发的 CLI（kwcli，命令为 kiwoomcli）以及面向 AI agent 的两个 MCP 服务器（规格检索与查询/下单执行）。密钥存于操作系统凭据存储，AI 下单默认关闭、需显式确认后才发送；另含 362 个 Python 示例、306 个 API 的 Postman Collection 与面向 agent 的 llms.txt。仓库代码为 Apache 2.0，CLI 源码不在公开仓库内，使用 OpenAPI 服务需遵守券商服务条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 337 个韩股/美股 API，提供 Python SDK、CLI 与 MCP 服务器三种形态
- kiwoom-spec-mcp 无需 app key 即可检索 API 规格并返回可执行示例代码
- App key 存入 OS 凭据存储，AI 下单默认禁用并需 confirm=true 显式确认
- 362 个 Python 示例与 612 个 Postman 请求（实盘/模拟环境）

## 适用场景

- 让 Claude 等 AI 通过 MCP 查询三星电子股价或我的账户余额
- 在 macOS/Linux 上不装영웅문 HTS 直接调用券商 REST API
- 用 Python SDK 与 WebSocket 示例构建实时行情或账户查询程序
- 用 Postman Collection 在模拟环境先行验证 API 请求

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: 국내·미국 주식 337개 API를 Python, CLI, AI 에이전트(MCP)로 바로 쓰는 키움증권 공식 저장소입니다.
> L23: Claude · Codex 등 AI  →  키움 MCP  →  kiwoomcli  →  키움 OpenAPI
> L77: |`mcp_spec/`, `mcp_exec/`|AI 에이전트용 MCP 서버 (스펙 검색 / 조회·주문)|

## 星数曲线

```mermaid
xychart-beta
    title "Kiwoom-Securities/Kiwoom-REST-API 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 74 --> 227
    line [86, 147, 180, 184, 192, 194, 195, 198, 199, 201, 202, 205, 206, 208, 209, 212, 213, 214, 215, 215]
```

2026-12-04 86 → 2027-01-02 215（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d0a8c40a359f` · [字段定义](../../DATASET.md)*
