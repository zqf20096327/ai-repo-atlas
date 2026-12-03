# PriorLabs/tabpfn-client

⭐ 258 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PriorLabs/tabpfn-client) · [官网](https://www.priorlabs.ai) · 组织维护

**表格基础模型 TabPFN 的云端 API 客户端库**

TabPFN 是面向表格数据的基础模型，本仓库是其官方 Python 客户端，通过云端 API 提供分类与回归预测。支持版本固定（v2–v4）、thinking mode（多档 effort 等级与超时/指标配置）、fit_with_cache 缓存拟合、模型保存加载（JSON 记录或 pickle）、submit_fit/submit_predict 异步提交与等待、拟合耗时统计及回归分布绘图。基于 token 认证，数据上传至服务端处理；thinking mode 仅支持 v3 模型，部分 effort 等级与每日拟合次数受账户配额限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 安装后数行代码完成表格分类/回归预测
- thinking mode 提供 7 档 effort 等级、超时与优化指标配置
- 拟合结果以 JSON 记录保存，可跨进程/机器加载复用
- submit_fit/submit_predict 支持异步提交与后续等待

## 适用场景

- 在 Python/Notebook 中对表格数据做分类与回归预测
- 拟合一次后多次预测或跨机器复用已拟合模型
- 长时间拟合任务异步提交、中断后恢复等待

## 场景标签

 · 领域:数据科学/表格机器学习

## 证据(README 行号)

> L12: TabPFN is a foundation model for tabular data that outperforms traditional methods while being dramatically faster.
> L33: - **TabPFN Client (this repo)**: Easy-to-use API client for cloud-based inference
> L25: This is a cloud-based service: your data will be sent to our servers for processing.

## 星数曲线

```mermaid
xychart-beta
    title "PriorLabs/tabpfn-client 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-25", "2026-11-29", "2026-12-03"]
    y-axis "stars" 251 --> 259
    line [253, 252, 253, 255, 256, 257, 258, 258]
```

2026-10-31 253 → 2026-12-03 258（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `31391437b14c` · [字段定义](../../DATASET.md)*
