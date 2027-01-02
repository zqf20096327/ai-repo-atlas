# Aaaaq-as/GrowMe

⭐ 149 · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Aaaaq-as/GrowMe) · 个人维护 · 中文 README

**让 AI 助手从反馈中持续学习的 agent 技能**

一个轻量级 agent 技能：帮助助手区分一次性请求与长期偏好、补记遗漏指令、在新示例上练习技能，并把有效经验存档以便后续会话使用。不改动模型权重，仅以带权限的记录文件承载学习结果；无脚本、无后台服务、无额外依赖，依赖宿主 agent 提供文件访问、搜索与编辑能力。默认英文，可会话内切换中文。安装方式为将 growme 文件夹复制进 agent 的 skills 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 区分一次性指令与长期偏好，需授权才保存经验
- 不修改模型权重，以记录文件承载学习结果
- 无脚本、无后台服务、无额外依赖
- 支持英文/中文会话内切换

## 适用场景

- 让助手记住我的固定写作/排版规则，避免每次重复纠正
- 在报告修改任务上练习并验证规则是否会失效
- 把已保存的规则限定到特定场景并撤销不再适用的记录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: GrowMe is a lightweight agent skill for learning from feedback. It helps an assistant tell a one-off request from a 
> L11: Copy the entire growme folder into your agent’s skills directory, including its references. Alternatively, ask an a

## 星数曲线

```mermaid
xychart-beta
    title "Aaaaq-as/GrowMe 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 31 --> 159
    line [41, 106, 137, 149, 149]
```

2026-12-25 41 → 2027-01-02 149（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fdfff36ae41f` · [字段定义](../../DATASET.md)*
