# CommonstackAI/TwinRouterBench

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/CommonstackAI/TwinRouterBench) · [官网](https://commonstackai.github.io/TwinRouterBench/) · 组织维护

**LLM 逐步路由评测基准：为 agent 每步调用选出足够的最便宜模型**

双轨评测基准：静态轨提供 970 条经降级搜索与混合模型执行验证的标签（520 条轨迹、5 种工作负载），以确定性 CLI 离线给路由打分；动态轨基于 mini-swe-agent 与锁定的 100 个 SWE-bench 用例（18 Astropy、82 Django）做实时逐调用路由评测，输出任务成功率与实际 API 花费。以 Python 包形式提供，pip 安装后暴露 data/static/dynamic/swe 四组 CLI；动态轨依赖 Docker、网络与 API 密钥，静态轨轻量依赖可离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态轨 970 标签 + 确定性离线打分 CLI，无需 API 密钥
- 动态轨对每个 agent 调用实时路由，在锁定 100 用例上比较
- 输出分层指标：tier 匹配率、轨迹通过率、成本节省分、USD 账目
- 提供开放数据构建管线与公共榜单提交协议

## 适用场景

- 为 coding agent 场景评估不同模型路由器的逐调用表现
- 按榜单提交协议对比自家路由器与基线的成本与成功率
- 用静态题库在离线环境复现数据构建与打分流程

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A two-track benchmark for choosing the cheapest sufficient LLM at every agent step.**
> L19:  TwinRouterBench combines execution-verified static supervision with live SWE-bench routing evaluation.
> L30: |**Static**|Cheapest-sufficient tier at each routed step, verified through downgrade search and mixed-model executi

## 星数曲线

```mermaid
xychart-beta
    title "CommonstackAI/TwinRouterBench 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 35 --> 41
    line [36, 37, 36, 37, 38, 39, 40, 40]
```

2026-12-04 36 → 2027-01-02 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `1d97056c9a79` · [字段定义](../../DATASET.md)*
