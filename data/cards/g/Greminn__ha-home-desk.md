# Greminn/ha-home-desk

⭐ 17 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/Greminn/ha-home-desk) · [官网](https://greminn.github.io/ha-home-desk/) · 个人维护

**Home Assistant 内的家务工单系统，AI 可辅助处理**

运行在 Home Assistant 内部的 helpdesk/工单集成：家庭成员、AI agent、Home Assistant 自动化均可提交工单，按 New/In Progress/Resolved/Closed 生命周期流转，支持 GitHub 风格标签、分类、优先级与搜索排序。Home Assistant Repairs 会自动生成并自动关闭工单；家庭成员可通过带照片和语音的表单报告（语音经 HA 语音转文字）。AI 功能可选且有总开关：Review With AI 仅给建议不可改动，Queue 交给用户自运行的 AI agent。服务返回真实数据供自动化调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工单生命周期自动流转，Repairs 工单自动生成并随修复自动关闭
- 家庭成员报告表单支持照片与语音（经 Home Assistant 语音转文字）
- AI 可选且有总开关：Review With AI 仅建议，Queue 交给自运行 agent
- 服务接口返回数据，供 AI 助手与自动化读写工单

## 适用场景

- 把家里待修的东西、家人的请求和以后的想法统一记录成工单跟进
- 让家庭 AI 助手读取和处理家务工单
- 将 Home Assistant Repairs 自动转为可跟踪的工单
- 让不会操作 HA 的家人通过简单表单提交带照片语音的报告

## 场景标签

 · 领域:智能家居/工单管理

## 证据(README 行号)

> L17: - **AI that advises first.** **Review With AI** asks the AI you chose in Settings to look at a ticket and say what 
> L18: - **AI is optional and has a master switch.** Turn off **Use AI** in Settings and every AI control disappears and H

## 星数曲线

```mermaid
xychart-beta
    title "Greminn/ha-home-desk 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-12-04 14 → 2027-01-02 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9c9db7445418` · [字段定义](../../DATASET.md)*
