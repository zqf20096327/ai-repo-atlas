# juventini10/Five-layer-memory-system

⭐ 27 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/juventini10/Five-layer-memory-system) · [官网](https://github.com/juventini10/Five-layer-memory-system) · 个人维护 · 中文 README

**让个人 AI 工具持续记住用户偏好的五层记忆系统**

通过 33 道问答收集用户的价值观、决策方式、行为节奏等信息，由各 AI 客户端据此建立五层记忆结构（核心/认知/行为/情境/潜意识），按年/季/月等频率更新。以 Markdown 规则文件与事件钩子形式分发到 13 个客户端（WorkBuddy、Trae CN、豆包办公、千问办公等），含 10 个联动 Skill、月度/周度校准与数字分身组件。安装依赖各端 AI 读取安装包自动执行，TeleAgent 为规划占位。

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

- 五层记忆结构按更新频率分层（年/季/月/触发式）
- 适配 13 个 AI 客户端，逐端通过 capability.yaml 声明能力
- 10 个联动 Skill（日志、对话、晨规划、知识包等）
- TSL 验证树脚本对每端做 L0-L7 机械自检

## 适用场景

- 让 AI 客户端跨会话记住我的工作习惯和偏好
- 用 33 道题生成个人底层洞察报告
- 在豆包办公/千问办公等中文客户端里维护长期记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6: > 适配 **13 端**（包内 13 个 `capability.yaml`；TeleAgent 为规划占位，不计入支持数）——WorkBuddy / Qoder CN / Qoder Desktop / Trae CN / Mi
> L46: 不是"喂一堆资料"，是让你答33道精心设计的题——关于你的取舍、你的盲点、你的行为模式。你手上的 AI（按 Step -0.5 判定的端能力装载）根据你的真实回答，自动建立起五层记忆结构：

## 星数曲线

```mermaid
xychart-beta
    title "juventini10/Five-layer-memory-system 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-04", "2026-12-18", "2026-12-23"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-24 24 → 2026-12-23 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `749e8502a177` · [字段定义](../../DATASET.md)*
