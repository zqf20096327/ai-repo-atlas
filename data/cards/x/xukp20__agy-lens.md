# xukp20/agy-lens

⭐ 23 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xukp20/agy-lens) · 个人维护 · 中文 README

**Antigravity Desktop 的本地遥测侧车：缓存/配额/成本观测**

以只读方式打开 Antigravity 会话 SQLite 数据库的本地侧车面板，提供 7 类上下文分解、40 轮 prompt 缓存诊断、跨会话缓存观测、7d/5h 双窗口配额对齐与官方重置追踪、API 等价成本日历热力图与请求速度统计；支持零知识 E2EE 多设备同步（BYOS 后端）与无头 SSH 部署。仅依赖 Node.js 24+ 内置模块，无 npm 安装步骤，严格只读、默认不读凭据文件。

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

- 40 轮 prompt 缓存诊断与跨会话缓存观测矩阵
- 7d/5h 双窗口配额对齐、燃尽率与多账户建议
- 纯 API 等价成本核算、16 周热力图与脱敏报告导出
- 零知识 E2EE 多设备同步，支持 R2/S3/WebDAV 等自选后端

## 适用场景

- 监控 Antigravity 会话的上下文与缓存命中情况
- 跟踪 Gemini 与第三方配额池的消耗与重置节奏
- 统计多设备、多账户的 API 等价成本并导出报告

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Local-first, strictly read-only telemetry sidecar for Antigravity Desktop &amp; CLI.
> L20: - **Strictly Read-Only & Low-Risk**: Opens Antigravity conversation databases read-only, never reads OAuth credenti
> L21: - **Zero External Runtime Dependencies**: Runs purely on Node.js 24+ built-ins (`node:sqlite`, `node:http`, vanilla

## 星数曲线

```mermaid
xychart-beta
    title "xukp20/agy-lens 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-24"]
    y-axis "stars" 8 --> 24
    line [9, 10, 13, 14, 15, 17, 19, 20, 21, 23, 23]
```

2026-11-25 9 → 2026-12-24 23（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `52f57b2e05e7` · [字段定义](../../DATASET.md)*
