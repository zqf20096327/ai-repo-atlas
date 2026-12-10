# Faixiang/Moodle-MCP

⭐ 210 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Faixiang/Moodle-MCP) · 个人维护

**给 MCP 客户端接入 Moodle 课程/作业/截止日期的只读 MCP 服务器**

单文件 Python 实现的 Moodle Web Service API MCP 服务器，提供 10 个只读工具：读取课程列表、近期更新、待交作业（按紧迫度分组）、测验状态、课程文件清单与周文件下载、周汇总摘要，并内置站点诊断工具。面向使用 Moodle 的学生/教师，通过 stdio JSON-RPC 2.0 接入 Claude Desktop、Cursor 等 MCP 客户端。零必需依赖，仅用 Python 标准库；站点在 Cloudflare 等 TLS 指纹 WAF 后时可选安装 curl_cffi。设计上无提交/选课/删除类端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个只读工具覆盖课程、作业、测验、截止日期与文件下载
- 零必需依赖，单文件 server.py 直接以 python server.py 运行
- 可选 curl_cffi 实现 browser TLS impersonation 以通过 Cloudflare WAF
- 文档提供 10 种语言版本

## 适用场景

- 通过 Claude Desktop 询问本周还有哪些作业未交
- 让 AI 代理汇总多门课的新增材料与截止日期
- 按周批量下载课程课件到本地文件夹

## 场景标签

 · 领域:教育/MCP 工具

## 证据(README 行号)

> L7: Read assignments, deadlines and course files straight out of the Moodle Web Service API — no browser, no scraping, n
> L68: - **stdio JSON-RPC 2.0** — drops into Claude Desktop, Cursor, Marvis or any MCP-compatible client

## 星数曲线

```mermaid
xychart-beta
    title "Faixiang/Moodle-MCP 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-16", "2026-11-20", "2026-12-07", "2026-12-10"]
    y-axis "stars" 204 --> 211
    line [205, 206, 208, 209, 210, 210]
```

2026-11-11 205 → 2026-12-10 210（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `8f6622e59bc4` · [字段定义](../../DATASET.md)*
