# brokenstring777/dsh-consult-advisor

⭐ 6 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/brokenstring777/dsh-consult-advisor) · [官网](https://www.npmjs.com/package/dsh-consult-advisor) · 个人维护 · 中文 README

**DSH 的只读第二模型顾问插件：审读、复核、脱敏**

作为 DeepSeek Harness/DSH Go 的插件运行，将主模型与一个独立的顾问模型配对：主模型执行工作，顾问模型只读、无工具、不执行动作，仅返回书面建议。提供 consult_advisor 工具（检查点审查、难题咨询、跨模型审查）、用户标记的盲审流程（强制全量确认与处置回执），以及可选的 turn-end 审查与周期性模式。出站上下文经统一管线处理：密钥/标识符脱敏、隐私分级、图像控制、发送前确认、大小预算与仅元数据日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 顾问模型只读、无工具、不执行动作，仅返回书面建议
- 统一出站管线：脱敏、隐私分级、预览确认、大小预算与仅元数据日志
- 全局默认与会话级覆盖分离（/advisor on|off、仅本聊天覆盖不回写）
- 0.13.0 起公开 28 个有效配置键，其余键保留兼容

## 适用场景

- 对主模型的输出做检查点审查与跨模型复核
- 对敏感内容在出站前做密钥/标识符脱敏
- 对关键任务执行用户标记的盲审流程

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: `dsh-consult-advisor` is a DeepSeek Harness plugin that pairs your main model with a second, independent advisor mod
> L15: 1. Install the plugin in DSH Desktop or DSH Go.

## 星数曲线

```mermaid
xychart-beta
    title "brokenstring777/dsh-consult-advisor 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-23 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8d8c237bf15c` · [字段定义](../../DATASET.md)*
