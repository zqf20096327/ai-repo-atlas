# PerryLink/dsh-fast

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-fast) · [官网](https://www.npmjs.com/package/dsh-fast) · 组织维护 · 中文 README

**DSH 会话性能诊断插件：定位延迟、上下文体量与缓存命中问题**

面向 DeepSeek Harness 的只读性能诊断插件：通过 O(1) 折叠会话事件流，统计会话加载/恢复耗时、工具溢写计数、compaction 次数与被遮蔽 token、系统提示词与工具 schema 的 token 占比，以及 LLM 缓存命中率，经 /fast 命令或 fast_report 工具输出五段式报告与阈值驱动的优化建议。采样异步落盘，不拦截模型请求路径；纯本地运行，不发起外网请求。以 dsh 插件形式安装，要求 DSH 0.4.0-rc.1 与 Node 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五段式性能报告：加载耗时、spill、compaction、上下文 token 构成、缓存命中率
- /fast 历史快照对比（默认保留 20 条），回溯上下文膨胀趋势
- 零热路径开销：事件监听+60s 异步定时器落盘，不阻塞模型请求
- 纯本地零外网，默认不记录工作目录路径

## 适用场景

- 长会话变慢或 token 消耗飙升时定位瓶颈环节
- 检查系统提示词与工具 schema 的 token 预算是否超标
- 排查提示词前缀抖动导致的 LLM 缓存失效

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: *Read-only performance diagnostics for DeepSeek Harness: session load timing, spill hits, compaction counts, contex
> L28: 长会话变慢或 token 消耗飙升时，很难一眼判断瓶颈出在历史加载、超大工具输出溢写、频繁 compaction、臃肿的系统提示词，还是提示词前缀抖动导致的 LLM 缓存失效。`dsh-fast` 以 O(1) 方式只读折叠会话事

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-fast 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `53e4d4fa063e` · [字段定义](../../DATASET.md)*
