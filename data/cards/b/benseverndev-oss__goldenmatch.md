# benseverndev-oss/goldenmatch

⭐ 142 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/benseverndev-oss/goldenmatch) · [官网](https://docs.bensevern.dev/) · 个人维护

**零配置实体分辨库：把脏数据去重合并成稳定主实体**

面向 Python（另有 Node/WASM、SQL、MCP 等多语言入口）的实体分辨工具：对 CSV 或内存表自动选择精确/模糊/概率匹配配置并输出可见的 config，将重复记录合并为带稳定 entity_id 的 golden record，提供逐字段来源追踪、survivorship 策略、merge/split、追加式事件时间线与哈希链审计日志，并可输出 Customer 360 视图。核心是 Arrow/Rust 计算引擎加事务型身份控制平面；Fellegi-Sunter 与 LLM 评分器为可选路径，支持 PPRL 隐私匹配与从 PDF/图像提取记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零配置去重：自动选择匹配规则，config 可检视、复用与接管（YAML/自定义规则）
- 稳定 entity_id（UUIDv7）跨运行持久，附逐字段 provenance、merge/split 与防篡改审计链
- 可选 Fellegi-Sunter 概率引擎与付费 LLM 评分器（llm_auto=True 显式开启）
- Python/TypeScript(WASM)/SQL(Postgres·DuckDB)/MCP 多接口，Arrow 原生、后端可替换

## 适用场景

- 把 CRM、账单系统等多来源客户记录去重成统一客户主档
- 需要知道每个字段值来自哪个源记录的合规审计场景
- 跨机构不共享原始数据的隐私保护记录链接
- 从 PDF/图像提取记录后做同一套实体分辨

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: Zero-config entity resolution for Python. Point it at a CSV or a table: it chooses how to match, shows you what it c
> L41: > **v3.21.0: No false alarms on small files, and no LLM calls you didn't ask for.** A correct run on
> L151: - **Beats the expert, out of the box.** On messy customer records, the opt-in Fellegi-Sunter engine beats hand-tun

## 星数曲线

```mermaid
xychart-beta
    title "benseverndev-oss/goldenmatch 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-12-05", "2026-12-14", "2026-12-18"]
    y-axis "stars" 138 --> 143
    line [139, 140, 141, 142, 142]
```

2026-11-19 139 → 2026-12-18 142（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ec9226acb02a` · [字段定义](../../DATASET.md)*
