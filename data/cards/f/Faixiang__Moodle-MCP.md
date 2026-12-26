# Faixiang/Moodle-MCP

⭐ 212 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Faixiang/Moodle-MCP) · 个人维护 · 中文 README

**Moodle 的零依赖 MCP 服务器：让 AI 代理读取作业、测验与文件**

单文件 Python MCP 服务器，封装 Moodle Web Service REST API，提供 10 个只读工具：课程列表、近期更新、待交作业（按截止时间分组）、测验状态、课程文件列表、按周下载文件、每周摘要与站点诊断。仅依赖标准库运行，可选 curl_cffi 应对 Cloudflare 等TLS指纹WAF（403/429 自动重建会话重试）。通过 stdio JSON-RPC 2.0 接入 Claude Desktop、Cursor 等任意 MCP 客户端，需 Moodle 3.x/4.x 启用 Web Services 及带相应权限的账户令牌。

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

- 零必需依赖：纯 Python 标准库单文件运行
- 10 个只读工具，代码中不存在提交/编辑/删除端点
- 可选 curl_cffi 浏览器 TLS 伪装，自动处理 403/429 重试
- 10 种语言文档，随附 moodle-course-watch 技能子模块

## 适用场景

- 让 Claude Desktop/Cursor 回答本周还有哪些作业要交
- 按周批量下载课程课件与作业附件到本地
- 在 MCP 客户端里查询各课程的测验完成状态与截止窗口

## 场景标签

 · 领域:教育技术/AI 生态工具

## 证据(README 行号)

> L68: - **stdio JSON-RPC 2.0** — drops into Claude Desktop, Cursor, Marvis or any MCP-compatible client
> L48: This project is the missing wrapper: **one single-file Python server, six read-only tools**, working against any Mo
> L91: |Python|3.8+ (standard library only)|

## 星数曲线

```mermaid
xychart-beta
    title "Faixiang/Moodle-MCP 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 208 --> 213
    line [209, 210, 211, 212, 211, 212, 212]
```

2026-11-27 209 → 2026-12-26 212（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `7a7de7f912fc` · [字段定义](../../DATASET.md)*
