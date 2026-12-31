# burnshall-ui/vibeCNC

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/burnshall-ui/vibeCNC) · 个人维护

**FANUC 车床 G 代码程序的桌面模拟与编辑器，带规则检查和可选 AI 审阅/生成**

面向 FANUC 0i-TF（G 代码 system A）车床程序的桌面应用，PyQt 构建编辑器与逐块回放的刀具路径模拟（半剖切屑去除、卡盘碰撞报告、位置显示与时间线），支持 G70–G76、G90/G92/G94 等循环展开。内置基于规则卡片的 linter（每条发现带严重级与规则 id）。AI 为可选功能：按车间规则审阅程序或从需求生成 G 代码，生成的草稿经 linter 检查并回传修正，最多三轮；支持 Claude、Ollama 或任何 OpenAI 兼容服务器，也可完全离线运行。README 明确警告模拟不等于程序安全，上机前须人工核验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FANUC 0i-TF 车床程序模拟：刀具路径逐块回放、材料去除与卡盘碰撞报告
- 基于 specs/fanuc_0i_tf 规则卡片的 linter，发现带严重级、稳定规则 id 与建议修复
- 可选 AI 审阅与生成，生成草稿经 linter 反馈修正最多三轮
- 三种后端：Claude API、Ollama、任意 OpenAI Chat Completions 服务器

## 适用场景

- 上机前在桌面逐块检查车床程序的走刀轨迹
- 用 linter 检查程序头、单位、刀补与循环参数问题
- 让 AI 按车间规则审阅或起草 G 代码片段
- 无 AI 后端的纯离线模拟教学环境

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: A desktop simulator and editor for FANUC lathe programs (0i-TF, G-code
> L46: - **AI, optional**: reviews the program in the editor against the shop rules,
> L75: Editor, simulation and linter work without AI; set `ai.offline: true` to run

## 星数曲线

```mermaid
xychart-beta
    title "burnshall-ui/vibeCNC 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d4ac3444b3c0` · [字段定义](../../DATASET.md)*
