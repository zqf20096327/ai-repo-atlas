# TIGER-AI-Lab/WebsiteBench

⭐ 1,261 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/TIGER-AI-Lab/WebsiteBench) · [官网](https://website-bench.com/) · 组织维护

**评测 agent 能否通过浏览器探索复刻全栈网站的基准**

提供 70 个网站任务与 46,916 个隐藏测试用例的基准：给定可浏览器探索的网站，agent 需逆向构建出外观与行为尽量一致的全栈版本。任务发布于 Harbor Hub 与 Hugging Face，通过 PyPI 包下载；运行依赖 Docker 与 Harbor 框架，通过 harbor run 以 --agent/--model 参数驱动不同模型执行。评分以功能检查通过且每个视觉检查点归一化 SSIM 达 0.99 为单例通过标准，任务奖励为通过用例占比。基准代码、任务定义与验证器为 Apache-2.0，参考网站内容仅供非商业研究使用。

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

- 70 个网站任务、46,916 个隐藏测试用例
- 评分结合功能检查与 SSIM≥0.99 的视觉检查点
- 通过 Harbor 框架以 --agent/--model 参数运行任意 agent/模型
- 任务经 PyPI 包 websitebench 下载，支持单个任务或全量运行

## 适用场景

- 评测不同 agent 复刻网站的全栈能力
- 对比多个模型在同一批浏览器探索任务上的表现
- 用参考解法（oracle agent）核对任务与验证器

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Given a production-level website they can explore through a browser, agents must reverse-engineer a full-stack versi
> L51: Each task has 302 to 2,016 hidden test cases. A case passes when its functional checks pass and every visual checkp

## 星数曲线

```mermaid
xychart-beta
    title "TIGER-AI-Lab/WebsiteBench 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 885 --> 1295
    line [919, 943, 954, 973, 995, 1031, 1035, 1042, 1052, 1075, 1044, 1059, 1082, 1104, 1085, 1109, 1131, 1151, 1179, 1202, 1236, 1250, 1254, 1259, 1260, 1261, 1261]
```

2026-12-04 919 → 2027-01-02 1,261（+342）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0af9a2eab184` · [字段定义](../../DATASET.md)*
