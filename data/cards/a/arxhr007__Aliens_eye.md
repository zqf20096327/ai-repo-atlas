# arxhr007/Aliens_eye

⭐ 5,293 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/arxhr007/Aliens_eye) · [官网](https://arxhr007.github.io/aliens-eye) · 个人维护

**用 ML+启发式扫描 7,700+ 平台定位用户名的 OSINT 引擎**

CLI 形式的用户名侦察工具：对 7,700+ 平台异步扫描某用户名是否注册，用 30 维 HTML 特征（HTTP 状态、DOM 结构、结构化数据、时序等）驱动启发式与逻辑回归模型双判器投票，输出 Found/Maybe/Not Found 及置信度；支持画像抽取（头像/简介）、跨站关联聚类、递归展开、域名注册检查、watch 模式、断点续扫与 Tor/代理。提供 selfcheck 校准、可重训练（--train）、JSON/CSV/HTML/PDF 等报告、Python API 与 MCP server。README 明确声明结果仅为待核验线索，随附模型仅基于 1,455 样本训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7,700+ 平台异步扫描，ML 模型与 30 信号启发式混合判定（0.9*ml+0.1*heuristic）
- 跨站关联聚类与递归用户名展开（--correlate / --recurse-depth）
- 401/403 等封锁页自动以浏览器式连接重试，可选 Patchright 真实浏览器复核
- 支持模型重训练、主动学习标注与冻结语料复现评估

## 适用场景

- 排查某用户名在各社交平台的注册情况
- 跨平台聚类关联同一人的多个账号画像
- 监控目标用户名的新增注册并推送告警
- 为 OSINT 工作流提供 Python API 或 MCP 接口

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L44: - **ML + heuristic detection** — a trained model blended with 30 structural signals (HTTP status, DOM shape, keywor
> L122: The blended probability maps to **Found / Maybe / Not Found** with a confidence percentage. The loaded model suppl

## 星数曲线

```mermaid
xychart-beta
    title "arxhr007/Aliens_eye 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4814 --> 5336
    line [4857, 4864, 4872, 4900, 4926, 4931, 4964, 4975, 5047, 5080, 5090, 5094, 5111, 5134, 5146, 5162, 5170, 5175, 5183, 5205, 5225, 5263, 5275, 5276, 5281, 5285, 5293]
```

2026-11-24 4,857 → 2026-12-23 5,293（+436）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2b2bf4a427d3` · [字段定义](../../DATASET.md)*
