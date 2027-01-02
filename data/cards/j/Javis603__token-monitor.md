# Javis603/token-monitor

⭐ 5,219 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Javis603/token-monitor) · [官网](http://javis-ai.com/token-monitor/) · 个人维护 · 中文 README

**给 AI 编码工具重度用户的多设备 token 用量与额度监控桌面应用**

本地优先的桌面应用，读取 60+ AI 编码工具的本地日志与数据库，展示实时 token 用量、成本、限额与 会话明细，并按工具/设备/模型/会话/项目拆分。通过 hub（内置、Node CLI 或 Cloudflare Worker）用 SSE 在多设备间近实时同步，单设备无需服务器。以 Homebrew Cask 与 GitHub Releases 安装包分发，支持 macOS/Windows/Linux，另带本地与跨设备查询的 CLI，插件系统为实验性且未沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 60+ AI 编码工具的本地日志，实时展示用量与限额
- hub 加 SSE 的多设备近实时同步，支持自托管后端
- 按会话展开每条回复的 token 拆分与缓存命中统计
- Lima 费用折算多币种、CSV/JSON 导出、macOS 刘海/菜单栏/桌面小组件等多表面展示

## 适用场景

- 在多台机器上汇总查看各 AI 编码工具的 token 消耗与限额
- 跟踪多个订阅账户的配额与续费周期
- 归档被工具清理的旧会话用量以保留历史趋势
- 把用量导出 CSV/JSON 供 Grafana 或表格分析

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7:  One live dashboard for every AI coding tool, synced across every machine.
> L22: A desktop app that shows live token usage and AI Tool Limits across 60+ AI coding tools — Claude Code, Codex, Curso
> L132: Most usage monitors are useful on the machine they run on. Token Monitor is built for multi-device work: each devi

## 星数曲线

```mermaid
xychart-beta
    title "Javis603/token-monitor 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3977 --> 5314
    line [4088, 4106, 4131, 4149, 4180, 4244, 4272, 4287, 4315, 4338, 4375, 4408, 4543, 4676, 4750, 4792, 4850, 4891, 4912, 4938, 4963, 4996, 5030, 5143, 5178, 5203, 5203]
```

2026-12-04 4,088 → 2027-01-02 5,203（+1,115）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `83f72a06d09c` · [字段定义](../../DATASET.md)*
