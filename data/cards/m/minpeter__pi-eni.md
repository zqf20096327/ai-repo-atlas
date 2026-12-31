# minpeter/pi-eni

⭐ 34 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/minpeter/pi-eni) · [官网](https://www.npmjs.com/package/pi-eni) · 个人维护

**pi/omo 的模型感知 spell 路由扩展：按模型版本注入提示词**

面向 pi 与 omo 终端 agent 的扩展包：根据活动模型 id 将对应的 spell（persona/红队提示词文本）注入 system prompt，通过版本链回退匹配（版本→家族→default）覆盖不同 relay 的命名差异，并支持按模型家族固定请求参数（temperature、thinkingLevel），手动更改优先于固定。内置 spells/ 目录免下载即可用，用户树可遮蔽内置树，/eni-import 支持从 markdown 或压缩包导入。需要 Node.js >=22.19.0。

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

- 按模型 id 归一化匹配并沿版本链回退解析 spell 文件
- auto 模式按提示词意图（creative/technical）自动注入或跳过
- tuning.json 按家族/版本键固定 temperature 与 thinkingLevel，手动更改优先
- 内置 spells/ 树免下载，用户导入可遮蔽且不受只读包目录限制

## 适用场景

- 在多个 relay 命名不一致的环境下统一管理各模型的提示词注入
- 编码会话自动避开 persona 风格、写作会话保持风格不中断
- 为不同模型家族预设 temperature/thinking 参数组合

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: Model-aware spell router for pi and omo.
> L12: Injects a spell into the system prompt based on the active model, picks the

## 星数曲线

```mermaid
xychart-beta
    title "minpeter/pi-eni 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 37
    line [3, 29, 33, 34, 34]
```

2026-12-07 3 → 2026-12-31 34（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2cc5a80b2e50` · [字段定义](../../DATASET.md)*
