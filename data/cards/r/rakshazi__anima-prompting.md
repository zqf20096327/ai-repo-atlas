# rakshazi/anima-prompting

⭐ 16 · Python · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/rakshazi/anima-prompting) · [官网](https://rakshazi.me/blog/anima-prompting-skill/) · 个人维护

**教 agent 写 Anima 提示词并经 ComfyUI 渲染的技能包**

面向 agent 的 Anima 模型提示技能：包含 SKILL.md、13 个参考文档（核心规则、多角色、风格、LoRA、渲染、编辑、成人内容等）、渲染/编辑/校验脚本、离线测试与 14 条评测用例。所有规则来自本机 ComfyUI 0.47.0 上对 turbo/base 等模型的实渲染验证，随附同种子对比示例。安装方式为将仓库克隆进 agent 的 skills 目录，运行仅需 Python 3 与 Pillow，渲染需另行部署 ComfyUI 及 Anima 模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示规则均经本地 ComfyUI 实渲染验证并附探针编号与设置表
- 内置 tag→post 数快照与 check_prompt.py/taglookup.py 提示词校验
- 提供 txt2img/img2img/inpaint 三类 ComfyUI 图与批量渲染脚本
- 覆盖单角色、多角色、4koma、LoRA 与成人内容等路线

## 适用场景

- 让 Claude 类 agent 按 Anima 模型规范生成提示词并渲染图像
- 排查多角色提示词中特征错绑、背景空白等生成问题
- 为 Anima LoRA 配置触发词与强度参数

## 场景标签

`提示工程` `图像生成` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: An agent skill for **Anima**, the 2B anime and illustration model from CircleStone Labs and Comfy Org. Anima reads D
> L71: Clone the repo into your agent's skills directory and keep the folder name `anima-prompting`; the skill's `name` fi

## 星数曲线

```mermaid
xychart-beta
    title "rakshazi/anima-prompting 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-28", "2026-12-31"]
    y-axis "stars" 5 --> 17
    line [6, 9, 12, 13, 14, 13, 14, 16, 16]
```

2026-12-04 6 → 2026-12-31 16（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `427132c744bd` · [字段定义](../../DATASET.md)*
