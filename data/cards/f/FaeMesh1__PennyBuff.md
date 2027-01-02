# FaeMesh1/PennyBuff

⭐ 12 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/FaeMesh1/PennyBuff) · 个人维护

**给预算型 LLM 用的 Blender 3D 建模提示词技能包**

一个开源 agent 技能（SKILL.md + 本地工具），把用户自己语言的一句话想法转成英文的 Blender 3D 建模提示词；ZIP 内含本地参考与草稿检查工具（需 Python 3.11+ 或 MCP 服务器连接），agent 可查阅 138 个设计研究与 132 个材质配色并检查提示词缺漏。使用用户已有的模型，无需训练或额外模型账号，但消耗更多 token；README 给出盲评打分与成本估算数据。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 写作指令可单独使用，ZIP 增加本地参考与草稿检查
- 138 个设计研究与 132 个材质配色供 agent 检索参考
- 支持多 agent 安装方式（Claude 插件上传、Claude Code/Codex/Hermes 等技能目录）
- README 附 6 场盲评打分与每提示词成本估算

## 适用场景

- 让预算型模型为 Blender 写出更完整的 3D 场景提示词
- 用中文描述想法并拿到英文 3D 建模提示词
- 通过 agent 在 Blender 中按提示词搭建并渲染场景

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: Leave that to your agent. **PennyBuff** is a skill that helps even a budget model turn an idea in your own language
> L151: **Download pennybuff.zip** and pick your app. To try just the writing instructions, give your agent SKILL.md with 
> L186: The local tools need Python 3.11+ or a connection to the MCP server. The writing instructions also work on their o

## 星数曲线

```mermaid
xychart-beta
    title "FaeMesh1/PennyBuff 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 12
    line [3, 10, 11, 11]
```

2026-12-30 3 → 2027-01-02 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `41a1bcbeeaa1` · [字段定义](../../DATASET.md)*
