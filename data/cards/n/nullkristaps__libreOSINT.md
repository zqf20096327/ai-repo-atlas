# nullkristaps/libreOSINT

⭐ 9 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/nullkristaps/libreOSINT) · 个人维护

**本地优先的 OSINT 与关联分析工作台**

面向安全研究人员的本地优先 OSINT 与关联分析工作台：以图画布组织调查，支持 15 种实体类型并自动去重；内置 DNS、证书、WHOIS/RDAP、端口、HTTP 头、网页文本、网络与新闻搜索、用户名检索等查询，结果按分支分组；支持代理路由、撤销/重做，每个调查存为单个 SQLite .case 文件。AI 调查员可运行于本地 Ollama，或通过用户自有 Claude Code 与订阅使用。需 Node.js 22+、Rust、Python 3.9+ 从源码构建（Tauri）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 种实体类型的图画布与自动去重
- 内置 DNS/证书/WHOIS/RDAP/端口/HTTP 头等 10 类查询
- AI 调查员可走本地 Ollama 或用户自有 Claude Code
- 每案单个 SQLite .case 文件，支持代理路由与撤销/重做

## 适用场景

- 对授权目标做 OSINT 信息收集与关联分析
- 在本地离线环境中运行 AI 辅助调查
- 用单一 .case 文件管理并归档调查案件

## 场景标签

`网络安全` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: A local-first OSINT and link-analysis workbench for security researchers.
> L7: **Features:** graph canvas · 15 entity types with automatic de-duplication · built-in lookups (DNS, certificates, do
> L11: Requires Node.js 22+, Rust and Python 3.9+ (on Windows, add Python to PATH). Windows also needs the Visual Studio C

## 星数曲线

```mermaid
xychart-beta
    title "nullkristaps/libreOSINT 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-19"]
    y-axis "stars" 6 --> 10
    line [7, 8, 9, 9]
```

2026-12-10 7 → 2026-12-19 9（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a8cc44def42e` · [字段定义](../../DATASET.md)*
