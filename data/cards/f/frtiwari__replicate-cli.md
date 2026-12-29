# frtiwari/replicate-cli

⭐ 438 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/frtiwari/replicate-cli) · [官网](https://frtiwari.github.io/replicate-cli/) · 个人维护

**在终端运行 Replicate 模型预测并流式输出的 CLI 客户端**

面向 Replicate 平台的命令行客户端：通过 replicate run / replicate predict 在终端或脚本中发起模型预测，支持流式输出、列出模型与查看 schema、--output 写出结果目录，配合仓库内 .replicate 配置文件指定默认模型与 token。定位人群为需要批量任务、快速原型与脚本化流水线的工程师；README 以 Windows 10/11 为目标环境，MIT 许可，并以访谈形式给出工作流说明与版本固定等使用建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端/脚本中运行预测并支持 --stream 流式输出
- 仓库级 .replicate 配置默认模型与 token 引用
- 列出模型与查看 schema，一次性发起预测
- 结果写入带日期目录并记录模型版本与输入哈希

## 适用场景

- 把图像/文本模型批量任务接入脚本流水线
- 快速原型：换参数跑变体并对比 JSON 输出
- 定时任务中固定模型版本保证结果可复现

## 场景标签

 · 领域:AI 基础设施/命令行工具

## 证据(README 行号)

> L25: Most mornings start with `replicate run` against a model I already know, piping output into a file. When I need som
> L59: Replicate Cli is a command line client for the Replicate platform. Replicate and model names referenced here are tr

## 星数曲线

```mermaid
xychart-beta
    title "frtiwari/replicate-cli 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 7 --> 477
    line [46, 185, 268, 378, 438, 438]
```

2026-12-24 46 → 2026-12-29 438（+392）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `08d4d9cd7b23` · [字段定义](../../DATASET.md)*
