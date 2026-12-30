# opensi-health/opensi-health

⭐ 3 · Go · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/opensi-health/opensi-health) · [官网](https://opensi.health) · 个人维护

**AI 服务在线状态的聚合监控页：一个页面查看各 AI 服务是否宕机**

以 Go 编写的单二进制状态页项目，将 200 余个 AI 相关服务（LLM API、网关、推理平台、编码工具、云服务）的可用性汇总到一页。每个服务的状态由三类信号标注：自测 API 探测、厂商官方状态页、用户报告；提供事件时间线、按日历史、月度可靠性报告、README 徽章、RSS 与状态 API，并内置 MCP 服务器供编码 Agent 查询。自托管需 Go 1.27.5+ 与 MySQL 8；非商业许可（PolyForm Noncommercial 1.0.0），代码 source available。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类来源信号标注（measured/official/crowd），状态可溯源
- 内置 MCP 服务器，Agent 可查询服务状态并监控自有网站
- 添加服务仅需修改 YAML，支持热重载
- 提供状态徽章、RSS、/api/v1 状态 API

## 适用场景

- 上线前查看依赖的 AI API 是否宕机
- 让编码 Agent 在归因前先查询模型服务状态
- 自托管监控自己的网站/API 并接收告警
- 在 README 中嵌入所依赖服务的状态徽章

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: - **Shows what is down right now**, on one page, with the services that have a problem at the top.
> L73: One Go binary (`opensi`), one MySQL 8 database.

## 星数曲线

```mermaid
xychart-beta
    title "opensi-health/opensi-health 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `139e2ef01da3` · [字段定义](../../DATASET.md)*
