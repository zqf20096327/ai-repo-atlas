# akfamily/aktools

⭐ 1,622 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/akfamily/aktools) · [官网](https://aktools.akfamily.xyz/) · 组织维护 · 中文 README

**把 AKShare 财经数据封装为 HTTP API 与 MCP 服务供 AI 助手调用**

AKTools 将开源财经数据接口库 AKShare 的近千个接口以两种形式暴露：一行命令启动的 HTTP API（任何能发 HTTP 请求的语言或软件可调用，支持 CSV/Excel 下载、60 秒结果缓存、访问令牌）与 MCP 服务（在 WorkBuddy、Cherry Studio、Cursor、Claude 等 AI 助手中以自然语言查询，助手通过 search_interfaces/describe_interface/get_data 三个工具完成取数）。本身不加工数据，只转发请求到 AKShare；要求 Python 3.11.5+，提供 Dockerfile 与 Gunicorn 生产部署方式，数据仅供学术研究。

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

- HTTP API 覆盖 AKShare 全部接口，返回标准 JSON，可下载 CSV/Excel
- MCP 服务提供 3 个工具，AI 助手可自然语言查询财经数据
- 60 秒结果缓存与 --token 访问令牌、代理配置等运行参数
- 提供 Dockerfile 与 Gunicorn 多进程生产部署

## 适用场景

- 用 Java/Go/Rust/MATLAB 等语言通过 HTTP 获取 A 股行情等财经数据
- 在 Cursor、Claude 等 AI 助手中用自然语言查询接口和取数
- 搭建局域网内多机共用的财经数据服务
- 配合 AKQuant 用一句话运行 AI 量化回测示例

## 场景标签

`金融量化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: > AKTools exposes AKShare's financial data as an HTTP API and an MCP server, so you can fetch it from any programmin
> L19: AKTools 把开源财经数据接口库 AKShare 的近千个接口变成两种开箱即用的服务：
> L22: - **MCP 服务**：在 WorkBuddy、Cherry Studio、Trae、CodeBuddy、通义灵码、Codex、Cursor、Claude 等 AI 助手中直接用自然语言提问，助手会自己查找接口、填写参数并取回数

## 星数曲线

```mermaid
xychart-beta
    title "akfamily/aktools 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1585 --> 1625
    line [1588, 1589, 1590, 1591, 1595, 1596, 1599, 1602, 1605, 1606, 1607, 1608, 1609, 1611, 1612, 1613, 1614, 1619, 1622]
```

2026-12-02 1,588 → 2027-01-01 1,622（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3f938f808ff5` · [字段定义](../../DATASET.md)*
