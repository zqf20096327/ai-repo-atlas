# NieLingfeng/Nautilus

⭐ 6 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/NieLingfeng/Nautilus) · 个人维护 · 中文 README

**给 DeepSeek Harness 加跨会话记忆与多会话协作的插件**

以 DSH 插件形式运行的学习层：所有会话共用分层记忆（语义/片段两级，自动编码与三段式召回），同目录会话通过「微聊群」互通消息，每会话提交三份任务方案并投票聚合（MoA 式），重要结论写入需用户批准才能读取的「秘密协议」条目。附带浮动工作台面板、白箱只读监控页与技能卡蒸馏/复现门控流程。安装依赖 DSH 宿主（dsh web），提供脚本启动与三种插件安装方式；协议保密性在无钥匙串平台有限制。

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

- 分层共享记忆：语义/片段两级、自动编码流水线、三因子召回与新旧事实裁决
- 微聊群与三方案投票聚合的多会话协作机制
- 秘密协议：AI 读取须申请、用户批准后发放一次性令牌
- RSI 技能卡闭环：决策日志→蒸馏→复现门控（≥5 次、≥60%）→注入

## 适用场景

- 让 DSH 的多个会话共享长期记忆，避免重复交代背景
- 给同一任务让多个会话各出方案并投票汇总
- 把重要约定存入受保护知识库，AI 读取需经批准
- 观察并蒸馏成功决策序列为可复用技能卡

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L6: 给 DeepSeek Harness 加一层**跨会话协作底座**：
> L39: - 工具：`memory_save` / `memory_recall` / `memory_consolidate` / `memory_stats` / `memory_forget`。
> L94: dsh plugin --profile <profile> add github:NieLingfeng/Nautilus

## 星数曲线

```mermaid
xychart-beta
    title "NieLingfeng/Nautilus 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-11 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `916d18b79eaf` · [字段定义](../../DATASET.md)*
