# WestFox-AwA/dsh-wish-specializer

⭐ 153 · JavaScript · BSD-3-Clause · 推送 2026-12-01 · [GitHub](https://github.com/WestFox-AwA/dsh-wish-specializer) · 个人维护 · 中文 README

**DSH 插件：发送前把一句话愿望补全为可执行要求**

面向 DSH（DeepSeek Harness）的 Web 插件，在用户按下发送前拦截输入，按审美基调、光影材质、构图层次、场景氛围、交互状态、验收口径等方向补写方向性建议并注入上下文，原文不改动；提供关闭/轻度/标准/重度四档（3000 token 预算）、顾问复核、权限审查、英文模式与双击 Enter 跳过。仅从仓库 Release 附件分发（private: true，不走 npm），要求 DSH ≥0.2.2-rc.1，作者通过 QQ 群提供版本公告与安装帮助。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 发送前拦截并注入三段方向性指导（制作建议/临时脚手架/Ask用户），共享 3000 token 上限
- 四档位控制展开程度与澄清提问配额（最多 3 问）
- 顾问用只读模型独立复核，权限支持审查/自动两种模式
- 不改写原文、不动宿主，注入内容可在消息卡片中回看

## 适用场景

- 用短提示词让 AI 生成精细单页作品时补全隐含要求
- 在 DSH 工作流中减少来回返工、明确验收口径
- 需要审查每次注入内容后再放行消息的场景

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: > 把一句话的愿望，特化成工作 AI 真正能照着做的要求。
> L24: - **不发 npm**（`private: true`），只从 Release 附件分发；

## 星数曲线

```mermaid
xychart-beta
    title "WestFox-AwA/dsh-wish-specializer 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-23"]
    y-axis "stars" 149 --> 154
    line [150, 151, 152, 153, 153]
```

2026-11-24 150 → 2026-12-23 153（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `db04f5f1b352` · [字段定义](../../DATASET.md)*
