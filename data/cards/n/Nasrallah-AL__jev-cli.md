# Nasrallah-AL/jev-cli

⭐ 22 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Nasrallah-AL/jev-cli) · [官网](https://jevcli.vectorz.app/) · 个人维护

**调用 Jev 模型的 CLI：输出类型化判定并可作 CI/Agent 门禁**

Node.js 命令行工具，封装 TypeSafe 的 Jev 判定模型：给定内容与固定答案集，返回各答案的概率。提供 verify/screen/classify/extract/rerank/match/route/gate 等 14 个子命令，支持管道、脚本与 CI 集成（exit code 2 表示判定命中）。输出表格、JSON、CSV、MD 等格式，支持 --dry-run、批量并发与图片输入（实验性）。通过 npm 安装并需 TypeSafe API key，或以 -P local 配合本地兼容服务器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个子命令覆盖验证、分类、抽取、重排、路由、工具调用门禁等判定任务
- 退出码契约使判定可直接用作 CI 门禁与 agent guardrail
- 支持 -P local 连接本地 Jev 兼容服务器，数据不出本机
- 附带 Claude Code 插件，提供 /jev:* 命令并替换压缩摘要流程

## 适用场景

- 在 CI 中用判定结果作为合并门禁
- 为 agent 工具调用加门禁：放行、转人工或拒绝
- 批量对文本做支持/矛盾验证与标签分类
- 用本地模型离线运行判定流程

## 场景标签

 · 领域:LLM 工具/开发者工具

## 证据(README 行号)

> L8: Fast, typed AI judgments from the command line, powered by TypeSafe's Jev model.
> L10: Jev does not write text. You give it content and a question with a fixed set of answers, and it returns a probabili
> L73: |Exit codes|`0` ok · `1` usage, config, input, or network error (stderr) · `2` a `--fail-on` condition matched. Cod

## 星数曲线

```mermaid
xychart-beta
    title "Nasrallah-AL/jev-cli 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-04", "2026-12-20"]
    y-axis "stars" 21 --> 24
    line [23, 22, 22]
```

2026-11-21 23 → 2026-12-20 22（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9eaedaefb874` · [字段定义](../../DATASET.md)*
