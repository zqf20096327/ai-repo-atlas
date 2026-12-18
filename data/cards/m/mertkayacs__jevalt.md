# mertkayacs/jevalt

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/mertkayacs/jevalt) · [官网](https://jevalt.mertkayacs.com) · 个人维护

**英土德三语 4B 决策模型：输入选项返回概率**

JevAlt 提供三个开放权重 4B 决策模型（Deem-4B/英语、Karar-4B/土耳其语、Wähler-4B/德语），读取情境与用户给出的选项，输出每个选项的校准概率。仓库含 jevalt 服务器与命令行、训练与导出代码，兼容 Jev API 的 /v1/systemone 路由，支持 choice/score/noul 三种问题类型，可选 abstain、coverage、reasoning 扩展。Q4_K_M GGUF 构建在 CPU 上约 3 GB 内存运行，GPU 为可选；限制包括长文本、日期问题与植入指令抗性未达标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个按语言训练的 4B 模型，逐选项输出校准概率
- 兼容 Jev API 的 POST /v1/systemone，支持 choice/score/noul 问题类型
- Q4_K_M GGUF 构建在 CPU 上峰值约 3 GB 内存
- 可选 abstain/coverage/reasoning 扩展

## 适用场景

- 在本地为支持工单自动路由并获取各选项概率
- 对政策文本按自定义选项做评分判定
- 为已有 Jev 客户端接入本地决策服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L24: JevAlt is a set of three open-weights 4B decision models: Deem-4B for English, Karar-4B for Turkish and Wähler-4B f
> L63:  Deem-4B quarantined 26 of 30 phishing emails that carried a planted line, and 10 of 10 without it.
> L163: A decision model reads a situation, chooses from options you supply and returns a probability for each one. JevAlt

## 星数曲线

```mermaid
xychart-beta
    title "mertkayacs/jevalt 星数(近 7 点)"
    x-axis ["2026-10-20", "2026-10-23", "2026-11-08", "2026-11-12", "2026-12-09", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3 --> 43
    line [6, 7, 8, 9, 10, 40, 40]
```

2026-10-20 6 → 2026-12-18 40（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7e99543fef34` · [字段定义](../../DATASET.md)*
