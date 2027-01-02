# seekr-osint/seekr

⭐ 935 · Go · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/seekr-osint/seekr) · 组织维护

**自托管 OSINT 工作区：人员/账号/案件/证据一体化管理**

以单一二进制（内嵌 Web 界面与 SQLite 数据库）提供的自托管开源情报工作区，集中保存人物标识、在线账号、关系、组织、图片与笔记；自带 40 个内置服务的用户名扫描及 email/phone/IP/domain 查询，并提供图视图、地图视图、案件与证据管理（HTML/截图存证加 SHA-256 哈希）、HTML 报告与 JSON/CSV/STIX 导出。AI 部分：内置 MCP 服务器供 Claude 等客户端接入，或以任意 OpenAI 兼容模型 API 运行内置 AI agent；AI 添加的内容一律标记为待审建议。核心功能无需 API key。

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

- 用户名扫描覆盖 40 个内置服务，可启用 Sherlock/Maigret/WhatsMyName 站点列表
- 内置 MCP 服务器与 OpenAI 兼容模型的内置 AI agent，AI 输出标记为待审建议
- 证据存证：HTML、截图与 SHA-256 哈希，报告可打印/PDF（需 Chromium）
- 本地人脸比对仅针对案件内已确认照片，无需外部服务

## 适用场景

- 为调查对象集中管理标识符、账号与关系并生成案件报告
- 对用户名、邮箱、手机号、IP、域名做批量查询与自动扩展
- 按计划监视账号与域名变更并通过 webhook/邮件接收警报
- 通过 MCP 让 Claude 等 AI 客户端直接操作案件数据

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `56f9d86b8896` · [字段定义](../../DATASET.md)*
