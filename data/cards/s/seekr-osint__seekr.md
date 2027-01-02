# seekr-osint/seekr

⭐ 937 · Go · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/seekr-osint/seekr) · 组织维护

**自托管 OSINT 工作台：集中管理人员、账号、案件与证据**

以单一二进制、内嵌 Web 界面与 SQLite 运行的自托管 OSINT 工作台，用于收集、核查并组织调查数据：用户名/邮箱/电话/IP/域名查询、40+ 内置服务扫描、关系与组织图谱、地图、媒体库、案件证据留存（HTML/截图/SHA-256）、报告与多格式导出。AI 使用方式有两种：通过内置 MCP 服务器让 Claude 等 AI 客户端直接操作，或由内置 AI agent 调用任意 OpenAI 兼容模型 API 自行执行调查；AI 添加的内容一律标记为待人工审核的建议。核心功能无需 API key，部分可选集成需要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，Claude 等 AI 客户端可直接操作
- 内置 AI agent 可用任意 OpenAI 兼容模型 API 运行调查
- 40+ 内置服务用户名扫描，可启用 Sherlock/Maigret/WhatsMyName 站点列表
- 证据捕获含截图与 SHA-256 哈希，导出 JSON/CSV/STIX 2.1/Maltego 链接列表

## 适用场景

- 为调查对象集中管理标识符、在线账号、关系与证据
- 批量扫描用户名在各平台的开销账号并逐条审核确认
- 通过 MCP 让 AI 客户端代为执行查询与结果整理
- 按案件组织调查流程并生成可打印的 HTML/PDF 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: seekr keeps everything you learn about a person in one place: identifiers, online accounts,
> L17: AI clients such as Claude can work with seekr directly through its built-in
> L19: OpenAI-compatible model API (built-in AI agent). Either way, with

## 星数曲线

```mermaid
xychart-beta
    title "seekr-osint/seekr 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 934 --> 936
    line [935, 935]
```

2027-01-01 935 → 2027-01-02 935（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9b9dfbb8a704` · [字段定义](../../DATASET.md)*
