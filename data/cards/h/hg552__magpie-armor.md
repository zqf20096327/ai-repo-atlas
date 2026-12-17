# hg552/magpie-armor

⭐ 207 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/hg552/magpie-armor) · [官网](https://www.npmjs.com/package/@maimaimai/opencode-armor-auth) · 个人维护 · 中文 README

**面向授权红队评测的 Magpie provider 加固插件**

Magpie 的 provider 插件：包住一个 OpenAI 兼容上游，把上游模型以 `armor/<model>` 形式暴露给 agent。在回复送达前施加传输层提示词包、对拒答/空答/截断回答用修复提示词重试、可选工具执行（run_command/write_file）与 best-of-N 候选加 selector 挑选；含按模型名自动识别的 Claude v31 链路与首轮被拒后的请求改写重试。面向拥有或获书面授权的红队测试与模型评测流程，明确声明不是安全过滤器；通过 magpie plugin add 或 release 压缩包安装，npm 通道可能滞后。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拒答/空答/截断回答的修复提示词重试与流式前缀缓冲
- 可选 best-of-N：candidates 采样配合 selector 模型挑选
- 按模型名自动识别 Claude v31 链路，页面可强制任意模型启用
- 无遥测，logFile 只写尝试元数据不写提示词正文

## 适用场景

- 在授权红队演练中对模型做受控评测
- 评测流程中减少拒答/截断导致的样本损失
- 用 selector 对多次候选采样做自动筛选

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L9: Armor 是一个 Magpie provider 插件，面向**有授权的红队测试与模型评测流程**。它包住一个 OpenAI 兼容的上游，在回复送达 agent 之前，施加传输层的提示词包、拒答/空答/截断回答的重试、可选工具执行
> L17: |Provider|把上游的模型暴露为 `armor/<model>`，启动时与手动刷新时从 `GET /models` 发现。|

## 星数曲线

```mermaid
xychart-beta
    title "hg552/magpie-armor 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 227
    line [3, 5, 44, 138, 207]
```

2026-12-13 3 → 2026-12-17 207（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `869cd404d74a` · [字段定义](../../DATASET.md)*
