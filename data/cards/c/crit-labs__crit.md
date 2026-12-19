# crit-labs/crit

⭐ 58 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/crit-labs/crit) · [官网](https://crit-hub.dev) · 组织维护

**供编码 agent 构建与优化定制 LLM 推理引擎的工具包**

crit 为编码 agent 提供构建高性能 LLM 推理引擎所需的运行时基础（请求调度、内存、文本、采样等原生 SDK）、按插件组织的推理加速策略库、在本机 GPU 上构建调优的算核模板，以及基于硬件物理上限的评测工具 crit-eval。工作流程由 agent 生成候选引擎、逐插件消融测量并记录成本。定位为开发工具链，终端产出是可服务的推理引擎而非直接面向最终用户的输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Core 原生 SDK：请求调度、内存预算、分词与采样等引擎基础件
- 推理策略条目库，每条含代码、插件接口与消融测试
- 算核以模板形式在本机针对具体 GPU 与模型构建调优，不下载预编译产物
- crit-eval 测量硬件带宽与矩阵乘速率作为性能上限参照

## 适用场景

- 让编码 agent 为指定开源模型生成可服务的推理引擎
- 为自己的推理引擎挑选并接入经过验证的加速策略插件
- 对自研引擎与既有引擎做同口径的速度与质量对比

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L4: ### Agentic toolkit for building and optimizing high-performance inference engines tailored to your GPU and desired 
> L83: **Core is the plumbing every engine needs,
> L217: `crit-eval` is a speed and quality measurement tool to compare inference engines honestly.

## 星数曲线

```mermaid
xychart-beta
    title "crit-labs/crit 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-19"]
    y-axis "stars" 47 --> 59
    line [48, 49, 50, 51, 52, 53, 54, 55, 57, 56, 57, 58, 58]
```

2026-11-20 48 → 2026-12-19 58（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5eaf9e7451a6` · [字段定义](../../DATASET.md)*
